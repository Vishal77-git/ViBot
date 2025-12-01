import tkinter as tk
from tkinter import scrolledtext
import pyttsx3, threading, speech_recognition as sr, winsound
from difflib import get_close_matches
from openai import OpenAI

# ------------------------------------------
# OPENAI API SETUP
# ------------------------------------------
openai_api_key = "HI"   # <<< PUT YOUR KEY HERE
client = OpenAI(api_key=openai_api_key)

recognizer = sr.Recognizer()

# ------------------------------------------
# AI RESPONSE USING OPENAI
# ------------------------------------------
def get_vibot_response(prompt):
    try:
        completion = client.chat.completions.create(
            model="gpt-4o-mini",
            messages=[
                {"role": "system", "content": "You are ViBot, a helpful chatbot."},
                {"role": "user", "content": prompt},
            ],
            max_tokens=200
        )
        return completion.choices[0].message.content
    except Exception as e:
        return f"Error: {str(e)}"
# ------------------------------------------
# SPEECH (New engine each time)
# ------------------------------------------
def speak(text):
    def run():
        engine = pyttsx3.init()
        engine.setProperty('rate', 155)
        engine.setProperty('volume', 0.9)
        engine.say(text)
        engine.runAndWait()
        engine.stop()
    threading.Thread(target=run, daemon=True).start()

# ------------------------------------------
# SOUND EFFECTS
# ------------------------------------------
def sound_send(): winsound.PlaySound("SystemAsterisk", winsound.SND_ALIAS)
def sound_receive(): winsound.PlaySound("SystemExclamation", winsound.SND_ALIAS)

# ------------------------------------------
# TYPEWRITER EFFECT
# ------------------------------------------
def typewriter_effect(text, tag="bot", speed=15):
    chat_window.config(state=tk.NORMAL)
    for i in range(len(text)):
        chat_window.insert(tk.END, text[i], tag)
        chat_window.update()
        chat_window.after(speed)
    chat_window.insert(tk.END, "\n")
    chat_window.config(state=tk.DISABLED)
    chat_window.yview(tk.END)

# ------------------------------------------
# DISPLAY USER
# ------------------------------------------
def display_user(msg):
    chat_window.config(state=tk.NORMAL)
    chat_window.insert(tk.END, f"You: {msg}\n", "user")
    chat_window.config(state=tk.DISABLED)
    chat_window.yview(tk.END)

# ------------------------------------------
# RESPONSE HANDLER (AI + speech)
# ------------------------------------------
def respond(user_input):
    sound_receive()

    # REQUEST AI RESPONSE
    response = get_vibot_response(user_input)

    # SPEAK instantly
    speak(response)

    # Animate message
    typewriter_effect(f"ViBot: {response}", "bot")

    if "bye" in user_input.lower():
        speak("Goodbye. See you soon.")
        root.after(2500, root.destroy)

# ------------------------------------------
# SEND
# ------------------------------------------
def send():
    text = user_entry.get().strip()
    if text == "":
        return
    sound_send()
    display_user(text)
    respond(text)
    user_entry.delete(0, tk.END)

# ------------------------------------------
# VOICE INPUT
# ------------------------------------------
def listen():
    try:
        with sr.Microphone() as source:
            typewriter_effect("ViBot: Listening...", "bot")
            recognizer.adjust_for_ambient_noise(source)
            audio = recognizer.listen(source)
            text = recognizer.recognize_google(audio)
            display_user(text)
            respond(text)
    except:
        speak("I could not hear properly. Please try again.")
        typewriter_effect("ViBot: Could not hear properly. Try again.", "bot")

# ------------------------------------------
# SYNTHWAVE GUI
# ------------------------------------------
root = tk.Tk()
root.title("ViBot - Your Personal Chatbot")
root.geometry("600x750")
root.resizable(False, False)

BG_MAIN = "#0A0014"
BG_PANEL = "#140026"
BG_CHAT = "#1B0033"
ENTRY_BG = "#26004D"
NEON_PINK = "#FF00FF"
NEON_BLUE = "#00E5FF"
NEON_PURPLE = "#B026FF"
WHITE = "#F0F0F0"

root.configure(bg=BG_MAIN)

# TITLE BAR
title = tk.Canvas(root, width=600, height=90, highlightthickness=0, bd=0)
title.pack()

for i in range(600):
    color = f"#{int(20+i*0.1):02x}00{int(70+i*0.2):02x}"
    title.create_line(i, 0, i, 90, fill=color)

title.create_text(
    300, 45,
    text="ViBot - Your Personal Chatbot",
    fill=NEON_BLUE,
    font=("Consolas", 26, "bold")
)

panel = tk.Frame(
    root, bg=BG_PANEL,
    highlightbackground=NEON_PURPLE,
    highlightthickness=3
)
panel.place(x=30, y=120, width=540, height=600)

chat_window = scrolledtext.ScrolledText(
    panel, wrap=tk.WORD, state=tk.DISABLED,
    bg=BG_CHAT, fg=WHITE, font=("Consolas", 12),
    insertbackground=NEON_BLUE, bd=0
)
chat_window.place(x=10, y=10, width=515, height=460)
chat_window.tag_config("user", foreground=NEON_BLUE)
chat_window.tag_config("bot", foreground=NEON_PINK)

user_entry = tk.Entry(
    panel, font=("Consolas", 14),
    bg=ENTRY_BG, fg=WHITE,
    insertbackground=NEON_BLUE,
    relief="flat", highlightbackground=NEON_PURPLE,
    highlightthickness=2
)
user_entry.place(x=10, y=480, width=360, height=50)

# BUTTON CREATOR
def neon_button(text, bg, fg, hover, cmd, x, y):
    btn = tk.Button(
        panel, text=text,
        font=("Consolas", 14, "bold"),
        bg=bg, fg=fg, activebackground=hover,
        relief="flat", cursor="hand2",
        command=cmd
    )

    def enter(e): btn.config(bg=hover, fg=BG_MAIN)
    def leave(e): btn.config(bg=bg, fg=fg)

    btn.bind("<Enter>", enter)
    btn.bind("<Leave>", leave)
    btn.place(x=x, y=y, width=150, height=50)
    return btn

send_button = neon_button("🚀 Send", NEON_PINK, BG_MAIN, NEON_BLUE, send, 380, 480)
voice_button = neon_button("🎤 Speak", NEON_BLUE, BG_MAIN, NEON_PINK,
                           lambda: threading.Thread(target=listen, daemon=True).start(),
                           380, 540)

# Border animation
def animate_border():
    colors = ["#FF00FF", "#FF33FF", "#FF66FF", "#FF33FF"]
    def loop(i=0):
        panel.config(highlightbackground=colors[i])
        root.after(150, lambda: loop((i+1) % len(colors)))
    loop()

animate_border()

# Startup
typewriter_effect("ViBot: Hello! How can I assist you today?", "bot")
speak("Hello! How can I assist you today?")

root.bind("<Return>", lambda e: send())

root.mainloop()