import os
import discord
from discord.ext import commands

TOKEN = os.getenv("DISCORD_TOKEN")
CHANNEL_ID = 1269998446400508150
MESSAGE = "ใส่ข้อความตรงนี้"
AMOUNT = 1

intents = discord.Intents.default()
intents.message_content = True

bot = commands.Bot(command_prefix="!", intents=intents)

@bot.event
async def on_ready():
    print(f"{bot.user.name} has connected to Discord!")
    channel = bot.get_channel(CHANNEL_ID)
    if channel:
        for _ in range(AMOUNT):
            await channel.send(content=MESSAGE)

bot.run(TOKEN)
