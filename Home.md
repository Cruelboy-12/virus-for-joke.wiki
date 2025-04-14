Welcome to the virus-for-joke wiki!


import os
import random
import time
import threading

# So‘zlar ro‘yxati
words = [
    "Salom", "Xayr", "Hello", "Bye", "Virus emas", "Hazil", "CMD", "Python",
    "Yashasin", "Kod", "Kompyuter", "Ehtiyot bo‘l!", "Xavfsizlik", "Uyqu yo‘q!"
]

# Funktsiya: CMD oynasini ochib so‘z yozish
def launch_cmd_spammer():
    end_time = time.time() + 60 * 60  # 1 soat
    while time.time() < end_time:
        word = random.choice(words)
        os.system(f'start cmd /k "echo {word}"')
        time.sleep(2)  # 2 soniya kutish

# O‘chirish fayli yaratish
def create_killer():
    with open("killer.bat", "w") as f:
        f.write("""@echo off
taskkill /f /im cmd.exe
echo CMD oynalari yopildi!
pause
""")

# Asosiy ish
if name == "main":
    print("CMD spamer ishga tushdi. Uni to‘xtatish uchun 'killer.bat' faylni ishga tushiring.")
    create_killer()
    threading.Thread(target=launch_cmd_spammer).start()