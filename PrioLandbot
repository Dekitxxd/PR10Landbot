"""
Discord Бот — Верификация + Система Заявок (Майнкрафт)
=======================================================
[A] СИСТЕМА ВЕРИФИКАЦИИ (через личные сообщения)
    !roles — публикует панель «Верификация на сервере».

    Процесс:
      1. Пользователь нажимает кнопку «Пройти верификацию».
      2. Бот пишет в ЛС: просит ввести игровой никнейм.
      3. После ввода — просит повторить.
      4. При совпадении:
           • Выдаётся роль ROLE_ID.
           • Ник на сервере: [&DiscordUsername](игровой_ник)
             Если Discord-юзернейм пуст или скрыт — используется игровой ник.

[B] СИСТЕМА ЗАЯВОК (Майнкрафт-авторизация)
    !ticketpanel — публикует панель заявок.

    Жизненный цикл заявки:
      1. ОТКРЫТА  — канал «заявка-от-{username}» в TICKET_CATEGORY_ID
      2. ЗАКРЫТА  → АРХИВ — канал «закрыт-{username}», creator теряет доступ,
                    появляются кнопки «Принять» и «Удалить».
      3. ПРИНЯТА  → канал «принято-{username}» перемещается в ACCEPTED_CATEGORY_ID,
                    creator теряет доступ.
      4. УДАЛЕНА  — канал стирается навсегда (только персонал).

Установка:
    pip install discord.py

Настройка:
    1. Вставьте BOT_TOKEN.
    2. Заполните все ID в секции КОНФИГУРАЦИЯ.
    3. Discord Developer Portal → Bot → включите:
         SERVER MEMBERS intent  (Privileged)
         MESSAGE CONTENT intent (Privileged)
    4. Права бота: Manage Channels, Manage Roles,
       Manage Nicknames, Send Messages, Read Message History, View Channel
    5. Запуск: python discord_bot_final.py
"""

import asyncio
import discord
from discord.ext import commands

# ══════════════════════════════════════════════════════════════════════════════
#  КОНФИГУРАЦИЯ
# ══════════════════════════════════════════════════════════════════════════════

BOT_TOKEN:            str = "Токен бота"       # токен бота
GUILD_ID:             int = 1476198615549481122        # ID сервера

# [A] Верификация
ROLE_ID:              int = 1482263505858990133        # роль для выдачи

# [B] Заявки
TICKET_CATEGORY_ID:   int = 1482331836192391309        # категория активных заявок
ARCHIVE_CATEGORY_ID:  int = 1483087259296202873        # архив закрытых заявок
ACCEPTED_CATEGORY_ID: int = 1483087469783290016        # архив принятых заявок
STAFF_ROLE_ID:        int = 1482332820754927716        # роль персонала

CLOSE_DELAY_SECONDS:  int = 5
WIPE_DELAY_SECONDS:   int = 5
DM_TIMEOUT:         float = 120.0

TICKET_TEMPLATE = """
Заполните информацию для получения доступа на Майнкрафт сервер:

**Возраст:**
**Чем планируете заниматься на сервере:**
**Немного о себе:**

Спасибо за понимание!
""".strip()

# ══════════════════════════════════════════════════════════════════════════════
#  БОТ
# ══════════════════════════════════════════════════════════════════════════════

intents = discord.Intents.default()
intents.message_content = True
intents.members = True

bot = commands.Bot(command_prefix="!", intents=intents)

EMBED_COLOR = discord.Colour(0xBF7D1B)

# Пользователи, чья верификация уже запущена (защита от двойного нажатия)
_verifying: set[int] = set()


# ══════════════════════════════════════════════════════════════════════════════
#  УТИЛИТЫ
# ══════════════════════════════════════════════════════════════════════════════

def embed(title: str, desc: str, footer: str = "") -> discord.Embed:
    """Создаёт embed с единым цветом #BF7D1B."""
    e = discord.Embed(title=title, description=desc, colour=EMBED_COLOR)
    if footer:
        e.set_footer(text=footer)
    return e


async def get_member(interaction: discord.Interaction) -> discord.Member | None:
    """Возвращает Member из interaction, подгружая при необходимости."""
    if interaction.guild is None:
        return None
    u = interaction.user
    if isinstance(u, discord.Member):
        return u
    try:
        return await interaction.guild.fetch_member(u.id)
    except (discord.NotFound, discord.HTTPException):
        return None


def channel_name(prefix: str, username: str) -> str:
    """Формирует безопасное имя канала: prefix-username (макс. 100 симв.)."""
    safe = "".join(
        c if c.isalnum() or c in "-_" else "-"
        for c in username.lower().replace(" ", "-")
    )
    return f"{prefix}-{safe}"[:100]


def staff_overwrites(
        guild: discord.Guild,
        staff_role: discord.Role,
) -> dict[discord.abc.Snowflake, discord.PermissionOverwrite]:
    """Права только для персонала + бота (создатель не включён)."""
    return {
        guild.default_role: discord.PermissionOverwrite(view_channel=False),
        staff_role: discord.PermissionOverwrite(
            view_channel=True, send_messages=True,
            read_message_history=True, manage_messages=True,
        ),
        guild.me: discord.PermissionOverwrite(
            view_channel=True, send_messages=True,
            read_message_history=True, manage_channels=True,
        ),
    }


async def move_channel(
        channel: discord.TextChannel,
        name: str,
        category: discord.CategoryChannel,
        overwrites: dict,
        reason: str,
) -> str | None:
    """
    Переименовывает и перемещает канал.
    Возвращает None при успехе или текст ошибки.
    """
    try:
        await channel.edit(name=name, category=category,
                           overwrites=overwrites, reason=reason)
        return None
    except discord.Forbidden:
        return "❌ У бота нет прав для перемещения канала."
    except discord.HTTPException as exc:
        return f"❌ Ошибка Discord API: `{exc}`"


# ══════════════════════════════════════════════════════════════════════════════
#  [A] ВЕРИФИКАЦИЯ — кнопка на сервере
# ══════════════════════════════════════════════════════════════════════════════

class RoleView(discord.ui.View):
    def __init__(self) -> None:
        super().__init__(timeout=None)

    @discord.ui.button(label="📋 Пройти верификацию",
                       style=discord.ButtonStyle.secondary,
                       custom_id="claim_role_button")
    async def claim_role(self, interaction: discord.Interaction,
                         button: discord.ui.Button) -> None:

        guild = interaction.guild
        member = await get_member(interaction)
        if not guild or not member:
            await interaction.response.send_message("❌ Ошибка.", ephemeral=True)
            return

        role = guild.get_role(ROLE_ID)
        if role is None:
            await interaction.response.send_message(
                embed=embed("⚠️ Ошибка настройки",
                            f"Роль `{ROLE_ID}` не найдена. Обратитесь к администратору."),
                ephemeral=True)
            return

        if role in member.roles:
            await interaction.response.send_message(
                embed=embed("ℹ️ Уже верифицированы",
                            f"У вас уже есть роль **{role.name}**."),
                ephemeral=True)
            return

        if member.id in _verifying:
            await interaction.response.send_message(
                embed=embed("⏳ Верификация уже начата",
                            "Проверьте личные сообщения от бота.\n\n"
                            "Если сообщение не пришло — разрешите ЛС от участников сервера "
                            "в настройках конфиденциальности."),
                ephemeral=True)
            return

        await interaction.response.send_message(
            embed=embed("📬 Проверьте личные сообщения",
                        "Бот написал вам в **личные сообщения**.\n\n"
                        "> Если сообщение не пришло:\n"
                        "> **Настройки → Конфиденциальность → ЛС от участников сервера**",
                        "У вас есть 2 минуты на каждый ответ"),
            ephemeral=True)

        bot.loop.create_task(_verify_via_dm(member, guild, role))


# ══════════════════════════════════════════════════════════════════════════════
#  [A] ВЕРИФИКАЦИЯ — диалог в ЛС
# ══════════════════════════════════════════════════════════════════════════════

async def _ask_dm(dm: discord.DMChannel, title: str, desc: str,
                  footer: str = "") -> None:
    """Отправляет embed в ЛС."""
    await dm.send(embed=embed(title, desc, footer))


async def _verify_via_dm(member: discord.Member, guild: discord.Guild,
                         role: discord.Role) -> None:
    """Двухшаговый диалог верификации через ЛС."""
    _verifying.add(member.id)
    retry_msg = "\n\nНажмите **Пройти верификацию** на сервере, чтобы начать заново."

    def dm_check(m: discord.Message) -> bool:
        return m.author.id == member.id and isinstance(m.channel, discord.DMChannel)

    try:
        try:
            dm = await member.create_dm()
        except discord.Forbidden:
            return

        # ── Шаг 1 ──
        await _ask_dm(dm, "🔐 Верификация — Шаг 1 из 2",
                      "Введите ваш **игровой никнейм**:",
                      "У вас есть 2 минуты на ответ")
        try:
            nick1 = (await bot.wait_for("message", check=dm_check,
                                        timeout=DM_TIMEOUT)).content.strip()
        except asyncio.TimeoutError:
            await _ask_dm(dm, "⏰ Время истекло",
                          "Верификация отменена." + retry_msg)
            return

        if not nick1:
            await _ask_dm(dm, "❌ Пустой никнейм",
                          "Никнейм не может быть пустым." + retry_msg)
            return
        if len(nick1) > 20:
            await _ask_dm(dm, "❌ Слишком длинный никнейм",
                          "Никнейм не может быть длиннее **20 символов**." + retry_msg)
            return

        # ── Шаг 2 ──
        await _ask_dm(dm, "🔁 Верификация — Шаг 2 из 2",
                      "Повторите ваш игровой никнейм для подтверждения:",
                      "У вас есть 2 минуты на ответ")
        try:
            nick2 = (await bot.wait_for("message", check=dm_check,
                                        timeout=DM_TIMEOUT)).content.strip()
        except asyncio.TimeoutError:
            await _ask_dm(dm, "⏰ Время истекло",
                          "Верификация отменена." + retry_msg)
            return

        if nick1 != nick2:
            await _ask_dm(dm, "❌ Никнеймы не совпадают",
                          f"Первый:  **{nick1}**\nВторой: **{nick2}**\n\n"
                          "Верификация отменена." + retry_msg)
            return

        # ── Выдаём роль ──
        try:
            await member.add_roles(role, reason=f"Верификация: {nick1}")
        except (discord.Forbidden, discord.HTTPException) as exc:
            await _ask_dm(dm, "❌ Ошибка выдачи роли",
                          f"`{exc}`\nОбратитесь к администратору.")
            return

        # ── Меняем ник: username(игровой_ник) ──
        base = member.name or nick1
        new_nick = f"{base}({nick1})"[:32]
        nick_note = ""
        try:
            await member.edit(nick=new_nick, reason=f"Верификация: {nick1}")
        except (discord.Forbidden, discord.HTTPException):
            nick_note = (f"\n\n⚠️ Не удалось изменить ник автоматически.\n"
                         f"Попросите администратора установить: `{new_nick}`")

        await _ask_dm(dm, "✅ Верификация пройдена!",
                      f"**Роль:** {role.name}\n"
                      f"**Игровой никнейм:** {nick1}\n"
                      f"**Ник на сервере:** `{new_nick}`{nick_note}",
                      "Добро пожаловать!")

    finally:
        _verifying.discard(member.id)


# ══════════════════════════════════════════════════════════════════════════════
#  [B] ЗАЯВКИ — Панель управления (архив закрытых заявок)
#  Кнопки: ✅ Принять | 🗑️ Удалить полностью
# ══════════════════════════════════════════════════════════════════════════════

class ReviewTicketView(discord.ui.View):
    """
    Появляется в канале после закрытия заявки.
    ✅ Принять  — переносит в ACCEPTED_CATEGORY_ID (принято-{username})
    🗑️ Удалить — безвозвратно уничтожает канал
    """

    def __init__(self, creator_username: str) -> None:
        super().__init__(timeout=None)
        self.creator_username = creator_username

    async def _staff_check(self, interaction: discord.Interaction
                           ) -> tuple[discord.Guild, discord.Member, discord.Role] | None:
        """Проверяет принадлежность к персоналу. Не трогает interaction.response."""
        guild = interaction.guild
        if not guild:
            return None
        member = await get_member(interaction)
        if not member:
            return None
        staff_role = guild.get_role(STAFF_ROLE_ID)
        if not staff_role or staff_role not in member.roles:
            return None
        return guild, member, staff_role

    # ── Принять заявку ──
    @discord.ui.button(label="✅ Принять заявку",
                       style=discord.ButtonStyle.secondary,
                       custom_id="accept_ticket_button")
    async def accept_ticket(self, interaction: discord.Interaction,
                            button: discord.ui.Button) -> None:
        await interaction.response.defer(ephemeral=True)

        ctx = await self._staff_check(interaction)
        if ctx is None:
            await interaction.followup.send(
                embed=embed("❌ Нет доступа", "Только персонал может принимать заявки."),
                ephemeral=True)
            return
        guild, member, staff_role = ctx

        cat = guild.get_channel(ACCEPTED_CATEGORY_ID)
        if not isinstance(cat, discord.CategoryChannel):
            await interaction.followup.send(
                embed=embed("⚠️ Ошибка настройки",
                            f"Категория принятых `{ACCEPTED_CATEGORY_ID}` не найдена."),
                ephemeral=True)
            return

        channel = interaction.channel
        if not isinstance(channel, discord.TextChannel):
            return

        err = await move_channel(
            channel,
            name=channel_name("принято", self.creator_username),
            category=cat,
            overwrites=staff_overwrites(guild, staff_role),
            reason=f"Принято: {member}",
        )
        if err:
            await interaction.followup.send(embed=embed("❌ Ошибка", err), ephemeral=True)
            return

        await channel.send(
            embed=embed("✅ Заявка принята",
                        f"Принял: {member.mention}",
                        "Архив принятых заявок"),
            view=DeleteTicketView())
        await interaction.followup.send(
            embed=embed("✅ Готово", "Заявка принята и перемещена."), ephemeral=True)

    # ── Удалить полностью ──
    @discord.ui.button(label="🗑️ Удалить полностью",
                       style=discord.ButtonStyle.secondary,
                       custom_id="wipe_ticket_button")
    async def wipe_ticket(self, interaction: discord.Interaction,
                          button: discord.ui.Button) -> None:
        await interaction.response.defer(ephemeral=True)

        ctx = await self._staff_check(interaction)
        if ctx is None:
            await interaction.followup.send(
                embed=embed("❌ Нет доступа", "Только персонал может удалять заявки."),
                ephemeral=True)
            return
        _, member, _ = ctx

        await interaction.followup.send(
            embed=embed("🗑️ Удаление",
                        f"Канал будет удалён через **{WIPE_DELAY_SECONDS} сек.**"),
            ephemeral=True)
        await asyncio.sleep(WIPE_DELAY_SECONDS)
        try:
            await interaction.channel.delete(reason=f"Удалено: {member}")  # type: ignore[union-attr]
        except (discord.Forbidden, discord.HTTPException):
            pass


# ══════════════════════════════════════════════════════════════════════════════
#  [B] ЗАЯВКИ — Финальное удаление (принятые каналы)
# ══════════════════════════════════════════════════════════════════════════════

class DeleteTicketView(discord.ui.View):
    """Одна кнопка удаления — размещается в принятых каналах."""

    def __init__(self) -> None:
        super().__init__(timeout=None)

    @discord.ui.button(label="🗑️ Удалить полностью",
                       style=discord.ButtonStyle.secondary,
                       custom_id="delete_ticket_button")
    async def delete_ticket(self, interaction: discord.Interaction,
                            button: discord.ui.Button) -> None:
        guild = interaction.guild
        member = await get_member(interaction)
        if not guild or not member:
            await interaction.response.send_message("❌ Ошибка.", ephemeral=True)
            return

        staff_role = guild.get_role(STAFF_ROLE_ID)
        if not staff_role or staff_role not in member.roles:
            await interaction.response.send_message(
                embed=embed("❌ Нет доступа", "Только персонал может удалять каналы."),
                ephemeral=True)
            return

        await interaction.response.send_message(
            embed=embed("🗑️ Удаление",
                        f"Канал будет удалён через **{WIPE_DELAY_SECONDS} сек.**"),
            ephemeral=True)
        await asyncio.sleep(WIPE_DELAY_SECONDS)
        try:
            await interaction.channel.delete(reason=f"Удалено: {member}")  # type: ignore[union-attr]
        except (discord.Forbidden, discord.HTTPException):
            pass


# ══════════════════════════════════════════════════════════════════════════════
#  [B] ЗАЯВКИ — Закрытие активной заявки
# ══════════════════════════════════════════════════════════════════════════════

class CloseTicketView(discord.ui.View):
    """Кнопка внутри активной заявки. Закрывает и перемещает в архив."""

    def __init__(self, creator_id: int, creator_username: str) -> None:
        super().__init__(timeout=None)
        self.creator_id = creator_id
        self.creator_username = creator_username

    @discord.ui.button(label="🔒 Закрыть заявку",
                       style=discord.ButtonStyle.secondary,
                       custom_id="close_ticket_button")
    async def close_ticket(self, interaction: discord.Interaction,
                           button: discord.ui.Button) -> None:
        guild = interaction.guild
        member = await get_member(interaction)
        if not guild or not member:
            await interaction.response.send_message("❌ Ошибка.", ephemeral=True)
            return

        staff_role = guild.get_role(STAFF_ROLE_ID)
        is_staff = bool(staff_role and staff_role in member.roles)

        if not is_staff and member.id != self.creator_id:
            await interaction.response.send_message(
                embed=embed("❌ Нет доступа",
                            "Закрыть заявку может только её автор или персонал."),
                ephemeral=True)
            return

        archive_cat = guild.get_channel(ARCHIVE_CATEGORY_ID)
        if not isinstance(archive_cat, discord.CategoryChannel):
            await interaction.response.send_message(
                embed=embed("⚠️ Ошибка настройки",
                            f"Архивная категория `{ARCHIVE_CATEGORY_ID}` не найдена."),
                ephemeral=True)
            return

        await interaction.response.send_message(
            embed=embed("🔒 Заявка закрывается...", "Перемещаю в архив."),
            ephemeral=True)
        await asyncio.sleep(CLOSE_DELAY_SECONDS)

        channel = interaction.channel
        if not isinstance(channel, discord.TextChannel):
            return

        # Явно лишаем создателя доступа
        ow = staff_overwrites(guild, staff_role) if staff_role else {
            guild.default_role: discord.PermissionOverwrite(view_channel=False),
            guild.me: discord.PermissionOverwrite(
                view_channel=True, send_messages=True,
                read_message_history=True, manage_channels=True),
        }
        try:
            creator = await guild.fetch_member(self.creator_id)
            ow[creator] = discord.PermissionOverwrite(view_channel=False)
        except (discord.NotFound, discord.HTTPException):
            pass

        err = await move_channel(
            channel,
            name=channel_name("закрыт", self.creator_username),
            category=archive_cat,
            overwrites=ow,
            reason=f"Закрыто: {member}",
        )
        if err:
            await channel.send(embed=embed("❌ Ошибка", err))
            return

        await channel.send(
            embed=embed("📦 Заявка закрыта",
                        f"Закрыл: {member.mention}\n\n"
                        "Автор заявки **лишён доступа** к каналу.\n"
                        "Персонал может ознакомиться с содержимым выше.",
                        "Принять или удалить заявку"),
            view=ReviewTicketView(creator_username=self.creator_username))


# ══════════════════════════════════════════════════════════════════════════════
#  [B] ЗАЯВКИ — Создание заявки
# ══════════════════════════════════════════════════════════════════════════════

class CreateTicketView(discord.ui.View):
    def __init__(self) -> None:
        super().__init__(timeout=None)

    @discord.ui.button(label="📝 Подать заявку",
                       style=discord.ButtonStyle.secondary,
                       custom_id="create_ticket_button")
    async def create_ticket(self, interaction: discord.Interaction,
                            button: discord.ui.Button) -> None:
        guild = interaction.guild
        member = await get_member(interaction)
        if not guild or not member:
            await interaction.response.send_message("❌ Ошибка.", ephemeral=True)
            return

        ticket_cat = guild.get_channel(TICKET_CATEGORY_ID)
        if not isinstance(ticket_cat, discord.CategoryChannel):
            await interaction.response.send_message(
                embed=embed("⚠️ Ошибка настройки",
                            f"Категория заявок `{TICKET_CATEGORY_ID}` не найдена."),
                ephemeral=True)
            return

        staff_role = guild.get_role(STAFF_ROLE_ID)
        if staff_role is None:
            await interaction.response.send_message(
                embed=embed("⚠️ Ошибка настройки",
                            f"Роль персонала `{STAFF_ROLE_ID}` не найдена."),
                ephemeral=True)
            return

        uname = member.name or str(member.id)
        ch_name = channel_name("заявка-от", uname)

        # Защита от дублирования
        for ch in ticket_cat.channels:
            if ch.name == ch_name:
                await interaction.response.send_message(
                    embed=embed("ℹ️ Заявка уже подана",
                                f"У вас уже есть активная заявка: {ch.mention}"),
                    ephemeral=True)
                return

        ow: dict[discord.abc.Snowflake, discord.PermissionOverwrite] = {
            guild.default_role: discord.PermissionOverwrite(view_channel=False),
            member: discord.PermissionOverwrite(
                view_channel=True, send_messages=True, read_message_history=True),
            staff_role: discord.PermissionOverwrite(
                view_channel=True, send_messages=True,
                read_message_history=True, manage_messages=True),
            guild.me: discord.PermissionOverwrite(
                view_channel=True, send_messages=True,
                read_message_history=True, manage_channels=True),
        }

        try:
            ticket_ch = await guild.create_text_channel(
                name=ch_name, category=ticket_cat, overwrites=ow,
                topic=f"Заявка от {member} (ID: {member.id})",
                reason=f"Заявка от {member}")
        except discord.Forbidden:
            await interaction.response.send_message(
                embed=embed("❌ Ошибка прав",
                            "Нет прав для создания канала в категории заявок."),
                ephemeral=True)
            return
        except discord.HTTPException as exc:
            await interaction.response.send_message(
                embed=embed("❌ Ошибка", f"Не удалось создать канал: `{exc}`"),
                ephemeral=True)
            return

        await ticket_ch.send(
            content=f"{member.mention}, заполните заявку ниже.\n{staff_role.mention}",
            embed=embed("📋 Заявка на Майнкрафт сервер", TICKET_TEMPLATE,
                        f"Заявка от: {member.display_name} • ID: {member.id}"),
            view=CloseTicketView(creator_id=member.id, creator_username=uname))

        await interaction.response.send_message(
            embed=embed("✅ Заявка создана",
                        f"Ваша заявка открыта: {ticket_ch.mention}\n\n"
                        "Заполните шаблон и ожидайте ответа персонала."),
            ephemeral=True)


# ══════════════════════════════════════════════════════════════════════════════
#  СОБЫТИЯ
# ══════════════════════════════════════════════════════════════════════════════

@bot.event
async def on_ready() -> None:
    for view in (RoleView(), CreateTicketView(),
                 CloseTicketView(0, ""), ReviewTicketView(""),
                 DeleteTicketView()):
        bot.add_view(view)
    print(f"✅ {bot.user}  |  команды: !roles  !ticketpanel")  # type: ignore[union-attr]


# ══════════════════════════════════════════════════════════════════════════════
#  КОМАНДЫ
# ══════════════════════════════════════════════════════════════════════════════

@bot.command(name="roles")
@commands.has_permissions(manage_roles=True)
async def cmd_roles(ctx: commands.Context) -> None:
    await ctx.send(
        embed=embed("🔐 Верификация на сервере",
                    "Для получения доступа пройдите верификацию.\n\n"
                    "• Нажмите кнопку — бот напишет в **личные сообщения**.\n"
                    "• Следуйте инструкциям и получите роль.\n\n"
                    "> Разрешите ЛС от участников сервера, если нет сообщения.",
                    "Верификация занимает менее 1 минуты"),
        view=RoleView())
    try:
        await ctx.message.delete()
    except (discord.Forbidden, discord.HTTPException):
        pass


@cmd_roles.error
async def cmd_roles_error(ctx: commands.Context, err: commands.CommandError) -> None:
    if isinstance(err, commands.MissingPermissions):
        await ctx.send("❌ Нужно право **Manage Roles**.", delete_after=8)
    else:
        raise err


@bot.command(name="ticketpanel")
@commands.has_permissions(manage_channels=True)
async def cmd_ticketpanel(ctx: commands.Context) -> None:
    await ctx.send(
        embed=embed("⛏️ Авторизация на Майнкрафт сервере",
                    "Хотите получить доступ на наш сервер?\n\n"
                    "• Нажмите кнопку и заполните заявку.\n"
                    "• Персонал рассмотрит её в ближайшее время.",
                    "Одна заявка на пользователя"),
        view=CreateTicketView())
    try:
        await ctx.message.delete()
    except (discord.Forbidden, discord.HTTPException):
        pass


@cmd_ticketpanel.error
async def cmd_ticketpanel_error(ctx: commands.Context, err: commands.CommandError) -> None:
    if isinstance(err, commands.MissingPermissions):
        await ctx.send("❌ Нужно право **Manage Channels**.", delete_after=8)
    else:
        raise err


# ══════════════════════════════════════════════════════════════════════════════
#  ЗАПУСК
# ══════════════════════════════════════════════════════════════════════════════

if __name__ == "__main__":
    bot.run('Токен бота')
