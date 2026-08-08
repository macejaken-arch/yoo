nexus-core-bot/
│
├── .env
├── requirements.txt
└── main.py
discord.py>=2.3.0
python-dotenv>=1.0.0
DISCORD_TOKEN=YOUR_BOT_TOKEN_HERE
GUILD_ID=YOUR_SERVER_GUILD_ID_HERE
import os
import asyncio
import logging
import discord
from discord import app_commands
from discord.ext import commands
from dotenv import load_dotenv

# ==========================================
# INITIALIZATION & LOGGING SETUP
# ==========================================
load_dotenv()
logging.basicConfig(level=logging.INFO, format="%(asctime)s | %(levelname)s | %(message)s")

TOKEN = os.getenv("DISCORD_TOKEN")
GUILD_ID = os.getenv("GUILD_ID")

intents = discord.Intents.default()
intents.message_content = True
intents.members = True
intents.presences = True


# ==========================================
# INTERACTIVE UI COMPONENTS
# ==========================================

# --- Ticket Modal (Support Form) ---
class TicketCreateModal(discord.ui.Modal, title="Submit Support Ticket"):
    subject = discord.ui.TextInput(
        label="Ticket Subject",
        placeholder="Brief description of your issue...",
        max_length=100,
        required=True
    )
    details = discord.ui.TextInput(
        label="Detailed Explanation",
        style=discord.TextStyle.paragraph,
        placeholder="Explain your request or issue in detail...",
        max_length=1000,
        required=True
    )

    async def on_submit(self, interaction: discord.Interaction):
        guild = interaction.guild
        category = discord.utils.get(guild.categories, name="TICKETS")
        if not category:
            category = await guild.create_category("TICKETS")

        # Create private ticket channel
        overwrites = {
            guild.default_role: discord.PermissionOverwrite(read_messages=False),
            interaction.user: discord.PermissionOverwrite(read_messages=True, send_messages=True),
            guild.me: discord.PermissionOverwrite(read_messages=True, send_messages=True)
        }
        
        channel_name = f"ticket-{interaction.user.name}".lower()
        ticket_channel = await guild.create_text_channel(
            name=channel_name,
            category=category,
            overwrites=overwrites
        )

        embed = discord.Embed(
            title=f"🎟️ Ticket: {self.subject.value}",
            description=self.details.value,
            color=discord.Color.blue()
        )
        embed.set_author(name=f"Opened by {interaction.user}", icon_url=interaction.user.display_avatar.url)
        embed.set_footer(text="A staff member will assist you shortly.")

        await ticket_channel.send(content=f"{interaction.user.mention}", embed=embed)
        await interaction.response.send_message(
            content=f"✅ Your ticket channel has been created: {ticket_channel.mention}",
            ephemeral=True
        )


# --- Ticket Panel View ---
class TicketLaunchView(discord.ui.View):
    def __init__(self):
        super().__init__(timeout=None)

    @discord.ui.button(label="Create Ticket", style=discord.ButtonStyle.primary, emoji="🎟️", custom_id="nexus_create_ticket")
    async def create_ticket_button(self, interaction: discord.Interaction, button: discord.ui.Button):
        await interaction.response.send_modal(TicketCreateModal())


# --- Self-Roles Dropdown Menu ---
class RoleSelect(discord.ui.Select):
    def __init__(self):
        options = [
            discord.SelectOption(label="Valorant Player", emoji="🎮", value="Valorant Player", description="Access Valorant gaming chats"),
            discord.SelectOption(label="CoD Player", emoji="🔫", value="CoD Player", description="Access Call of Duty chats"),
            discord.SelectOption(label="GTA Player", emoji="🚗", value="GTA Player", description="Access GTA V chats"),
            discord.SelectOption(label="Announcements Ping", emoji="📢", value="Announcements Ping", description="Get pinged for server announcements"),
            discord.SelectOption(label="Event Ping", emoji="🎉", value="Event Ping", description="Get pinged for community events")
        ]
        super().__init__(placeholder="Select your roles...", min_values=0, max_values=len(options), custom_id="nexus_self_roles")

    async def callback(self, interaction: discord.Interaction):
        await interaction.response.defer(ephemeral=True)
        member = interaction.user
        guild = interaction.guild

        # Get or create selected roles
        added_roles = []
        removed_roles = []

        all_role_names = [opt.value for opt in self.options]
        
        for option_val in all_role_names:
            role = discord.utils.get(guild.roles, name=option_val)
            if not role:
                role = await guild.create_role(name=option_val)

            if option_val in self.values:
                if role not in member.roles:
                    await member.add_roles(role)
                    added_roles.append(role.name)
            else:
                if role in member.roles:
                    await member.remove_roles(role)
                    removed_roles.append(role.name)

        status_msg = []
        if added_roles:
            status_msg.append(f"🟢 **Added:** {', '.join(added_roles)}")
        if removed_roles:
            status_msg.append(f"🔴 **Removed:** {', '.join(removed_roles)}")
        if not status_msg:
            status_msg.append("No role changes made.")

        await interaction.followup.send("\n".join(status_msg), ephemeral=True)


class RoleSelectView(discord.ui.View):
    def __init__(self):
        super().__init__(timeout=None)
        self.add_item(RoleSelect())


# ==========================================
# BOT CLIENT DEFINITION & COGS
# ==========================================

class NexusCoreBot(commands.Bot):
    def __init__(self):
        super().__init__(
            command_prefix="!",
            intents=intents,
            help_command=None
        )

    async def setup_hook(self):
        # Register persistent views so buttons work across bot restarts
        self.add_view(TicketLaunchView())
        self.add_view(RoleSelectView())

        # Sync slash commands locally if GUILD_ID is given for instant update, or globally
        if GUILD_ID:
            guild = discord.Object(id=int(GUILD_ID))
            self.tree.copy_global_to(guild=guild)
            synced = await self.tree.sync(guild=guild)
            logging.info(f"Synced {len(synced)} command(s) to target Guild ID: {GUILD_ID}")
        else:
            synced = await self.tree.sync()
            logging.info(f"Synced {len(synced)} command(s) globally.")

    async def on_ready(self):
        logging.info(f"Logged in as {self.user} (ID: {self.user.id})")
        await self.change_presence(
            activity=discord.Activity(
                type=discord.ActivityType.watching,
                name="Nexus Community | /help"
            )
        )


bot = NexusCoreBot()


# ==========================================
# COMMAND MODULES / COGS
# ==========================================

# --- 1. Core & Utility Commands ---
class UtilityCog(commands.Cog):
    def __init__(self, bot: commands.Bot):
        self.bot = bot

    @app_commands.command(name="ping", description="Check bot latency and API status.")
    async def ping(self, interaction: discord.Interaction):
        latency = round(self.bot.latency * 1000)
        embed = discord.Embed(
            title="🏓 Pong!",
            description=f"Latency: **{latency}ms**",
            color=discord.Color.green()
        )
        await interaction.response.send_message(embed=embed)

    @app_commands.command(name="serverinfo", description="Display full server statistics and insights.")
    async def serverinfo(self, interaction: discord.Interaction):
        guild = interaction.guild
        embed = discord.Embed(title=f"📊 {guild.name} Server Overview", color=discord.Color.blurple())
        if guild.icon:
            embed.set_thumbnail(url=guild.icon.url)

        embed.add_field(name="Owner", value=guild.owner.mention, inline=True)
        embed.add_field(name="Total Members", value=str(guild.member_count), inline=True)
        embed.add_field(name="Channels", value=str(len(guild.channels)), inline=True)
        embed.add_field(name="Roles", value=str(len(guild.roles)), inline=True)
        embed.add_field(name="Created On", value=guild.created_at.strftime("%b %d, %Y"), inline=True)
        embed.add_field(name="Boost Level", value=f"Tier {guild.premium_tier} ({guild.premium_subscription_count} Boosts)", inline=True)

        await interaction.response.send_message(embed=embed)

    @app_commands.command(name="userinfo", description="Get detailed profile data for a member.")
    @app_commands.describe(user="The member to view profile information for")
    async def userinfo(self, interaction: discord.Interaction, user: discord.Member = None):
        member = user or interaction.user
        roles = [r.mention for r in member.roles if r.name != "@everyone"]
        
        embed = discord.Embed(title=f"👤 User Profile: {member.display_name}", color=member.color)
        embed.set_thumbnail(url=member.display_avatar.url)
        embed.add_field(name="User Tag", value=str(member), inline=True)
        embed.add_field(name="Account Created", value=member.created_at.strftime("%b %d, %Y"), inline=True)
        embed.add_field(name="Joined Server", value=member.joined_at.strftime("%b %d, %Y"), inline=True)
        embed.add_field(name=f"Roles ({len(roles)})", value=" ".join(roles) if roles else "None", inline=False)

        await interaction.response.send_message(embed=embed)


# --- 2. Moderation & Admin Commands ---
class ModerationCog(commands.Cog):
    def __init__(self, bot: commands.Bot):
        self.bot = bot

    @app_commands.command(name="clear", description="Purge a specified number of messages from this channel.")
    @app_commands.checks.has_permissions(manage_messages=True)
    @app_commands.describe(amount="Number of messages to delete (1-100)")
    async def clear(self, interaction: discord.Interaction, amount: int):
        if amount < 1 or amount > 100:
            await interaction.response.send_message("❌ Please enter a number between 1 and 100.", ephemeral=True)
            return

        await interaction.response.defer(ephemeral=True)
        deleted = await interaction.channel.purge(limit=amount)
        await interaction.followup.send(f"🧹 Successfully cleared **{len(deleted)}** messages.", ephemeral=True)

    @app_commands.command(name="kick", description="Kick a member from the server.")
    @app_commands.checks.has_permissions(kick_members=True)
    async def kick(self, interaction: discord.Interaction, member: discord.Member, reason: str = "No reason provided"):
        await member.kick(reason=reason)
        embed = discord.Embed(
            title="Member Kicked",
            description=f"👢 {member.mention} has been kicked.\n**Reason:** {reason}",
            color=discord.Color.orange()
        )
        await interaction.response.send_message(embed=embed)

    @app_commands.command(name="ban", description="Ban a member from the server.")
    @app_commands.checks.has_permissions(ban_members=True)
    async def ban(self, interaction: discord.Interaction, member: discord.Member, reason: str = "No reason provided"):
        await member.ban(reason=reason)
        embed = discord.Embed(
            title="Member Banned",
            description=f"🔨 {member.mention} has been permanently banned.\n**Reason:** {reason}",
            color=discord.Color.red()
        )
        await interaction.response.send_message(embed=embed)


# --- 3. Community Systems & Setup ---
class CommunitySetupCog(commands.Cog):
    def __init__(self, bot: commands.Bot):
        self.bot = bot

    @app_commands.command(name="setup_tickets", description="Deploy the interactive ticket creation panel.")
    @app_commands.checks.has_permissions(administrator=True)
    async def setup_tickets(self, interaction: discord.Interaction):
        embed = discord.Embed(
            title="📩 Community Support Desk",
            description="Need support, partnerships, or staff assistance?\nClick the button below to open a private ticket channel.",
            color=discord.Color.blue()
        )
        embed.set_footer(text="Nexus Core Support System")
        await interaction.channel.send(embed=embed, view=TicketLaunchView())
        await interaction.response.send_message("✅ Ticket panel deployed successfully.", ephemeral=True)

    @app_commands.command(name="setup_roles", description="Deploy the self-assignable role selection panel.")
    @app_commands.checks.has_permissions(administrator=True)
    async def setup_roles(self, interaction: discord.Interaction):
        embed = discord.Embed(
            title="🎭 Self-Assignable Roles",
            description="Select your gaming preferences, platforms, and notification pings using the drop-down menu below.",
            color=discord.Color.purple()
        )
        embed.set_footer(text="Nexus Role Selector")
        await interaction.channel.send(embed=embed, view=RoleSelectView())
        await interaction.response.send_message("✅ Role selection panel deployed successfully.", ephemeral=True)


# --- Event Listeners ---
class EventsCog(commands.Cog):
    def __init__(self, bot: commands.Bot):
        self.bot = bot

    @commands.Cog.listener()
    async def on_member_join(self, member: discord.Member):
        logging.info(f"New member joined: {member}")
        
        # Send a welcome embed to 'main-chat' or system channel if available
        channel = discord.utils.get(member.guild.text_channels, name="main-chat") or member.guild.system_channel
        if channel:
            embed = discord.Embed(
                title=f"Welcome to {member.guild.name}!",
                description=f"Hey {member.mention}, welcome! Check out the rules and head over to self-roles to grab your channels.",
                color=discord.Color.teal()
            )
            embed.set_thumbnail(url=member.display_avatar.url)
            await channel.send(embed=embed)


# ==========================================
# MAIN RUNNER
# ==========================================

async def main():
    async with bot:
        await bot.add_cog(UtilityCog(bot))
        await bot.add_cog(ModerationCog(bot))
        await bot.add_cog(CommunitySetupCog(bot))
        await bot.add_cog(EventsCog(bot))
        await bot.start(TOKEN)

if __name__ == "__main__":
    asyncio.run(main())
pip install discord.py python-dotenv
python main.py

