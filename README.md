import tkinter as tk
from tkinter import ttk, messagebox
from PIL import Image, ImageTk, ImageSequence
import sys
import os
import time
import importlib

import modulo_buscar_pdf
import modulo_renomear
import modulo_copiar_arquivos
import modulo_flange_generator

# ---------- CONFIG ----------
USUARIOS = {
    "ADM": "123",
    "LUCAS": "002353",
    "MASSAO": "002323"
}

GIF_SPLASH = "splash.gif"
ICONE = "any.ico"
CINZA = "#9e9e9e"

MODULOS = [
    ("Carregando buscador PDF...", "modulo_buscar_pdf"),
    ("Carregando renomeador...", "modulo_renomear"),
    ("Carregando copiador de arquivos...", "modulo_copiar_arquivos")
]

# ---------- CAMINHO SEGURO ----------
def caminho_recurso(relativo):
    try:
        base = sys._MEIPASS
    except:
        base = os.path.abspath(".")
    return os.path.join(base, relativo)

# ---------- CENTRALIZAR ----------
def centralizar_janela(janela, largura, altura):
    janela.update_idletasks()
    tela_largura = janela.winfo_screenwidth()
    tela_altura = janela.winfo_screenheight()
    x = (tela_largura // 2) - (largura // 2)
    y = (tela_altura // 2) - (altura // 2)
    janela.geometry(f"{largura}x{altura}+{x}+{y}")

# ---------- SPLASH ----------
class Splash(tk.Toplevel):
    def __init__(self, master):
        super().__init__(master)
        self.overrideredirect(True)
        self.configure(bg="black")

        try:
            self.iconbitmap(caminho_recurso(ICONE))
        except:
            pass

        largura = 500
        altura = 330
        centralizar_janela(self, largura, altura)

        style = ttk.Style(self)
        style.theme_use("default")
        style.configure("cinza.Horizontal.TProgressbar",
                        background=CINZA,
                        troughcolor="#222222")

        self.label = tk.Label(self, bg="black")
        self.label.pack(expand=True, fill="both")

        self.lbl_texto = tk.Label(
            self,
            text="Iniciando sistema...",
            font=("Segoe UI", 12, "bold"),
            fg="white",
            bg="black"
        )
        self.lbl_texto.pack(pady=5)

        self.progress = ttk.Progressbar(
            self,
            orient="horizontal",
            length=400,
            mode="determinate",
            maximum=len(MODULOS),
            style="cinza.Horizontal.TProgressbar"
        )
        self.progress.pack(pady=10)

        self.frames = []
        self.load_gif()
        self.index = 0
        self.animar()

        self.etapa = 0
        self.after(200, self.carregar_modulos)

    def load_gif(self):
        gif = Image.open(caminho_recurso(GIF_SPLASH))
        for frame in ImageSequence.Iterator(gif):
            frame = frame.resize((500, 260))
            self.frames.append(ImageTk.PhotoImage(frame))

    def animar(self):
        self.label.configure(image=self.frames[self.index])
        self.index = (self.index + 1) % len(self.frames)
        self.after(60, self.animar)

    def carregar_modulos(self):
        if self.etapa < len(MODULOS):
            texto, modulo = MODULOS[self.etapa]
            self.lbl_texto.config(text=texto)

            try:
                importlib.import_module(modulo)
            except:
                pass

            self.etapa += 1
            self.progress["value"] = self.etapa
            self.after(500, self.carregar_modulos)
        else:
            self.lbl_texto.config(text="Sistema pronto")
            self.after(400, self.finalizar)

    def finalizar(self):
        self.destroy()
        janela.deiconify()

# ---------- ABRIR MODULOS ----------
def abrir_buscar_pdf():
    modulo_buscar_pdf.main()

def abrir_renomear_pdf():
    modulo_renomear.main()

def abrir_copiar_arquivos():
    modulo_copiar_arquivos.main()

def abrir_jogo():
    modulo_flange_generator.main()


# ---------- MENU PRINCIPAL ----------
def abrir_menu(usuario):
    menu = tk.Toplevel(janela)
    menu.withdraw()
    menu.title("Menu")
    menu.configure(bg="#1e1e1e")
    menu.resizable(False, False)

    try:
        menu.iconbitmap(caminho_recurso(ICONE))
    except:
        pass

    centralizar_janela(menu, 700, 550)

    def sair():
        menu.destroy()
        janela.deiconify()

    menu.protocol("WM_DELETE_WINDOW", sair)

    tk.Label(menu, text=f"Bem Vindo, {usuario}\n\nComo Posso Te Ajudar?",
             font=("Segoe UI", 18, "bold"),
             fg="white", bg="#1e1e1e").pack(pady=40)

    frame = tk.Frame(menu, bg="#1e1e1e")
    frame.pack()

    tk.Button(frame, text="Buscar PDFs", width=30, height=2,
              font=("Segoe UI", 12, "bold"),
              bg=CINZA, fg="white", relief="flat",
              command=abrir_buscar_pdf).grid(row=0, column=0, pady=10)

    tk.Button(frame, text="Renomear PDFs", width=30, height=2,
              font=("Segoe UI", 12, "bold"),
              bg=CINZA, fg="white", relief="flat",
              command=abrir_renomear_pdf).grid(row=1, column=0, pady=10)

    tk.Button(frame, text="Copiar Arquivos", width=30, height=2,
              font=("Segoe UI", 12, "bold"),
              bg=CINZA, fg="white", relief="flat",
              command=abrir_copiar_arquivos).grid(row=2, column=0, pady=10)

    # ---------- BOTÃO NOVO ADICIONADO ----------
    tk.Button(frame, text="​Criação De Flange", width=30, height=2,
              font=("Segoe UI", 12, "bold"),
              bg=CINZA, fg="white", relief="flat",
              command=abrir_jogo).grid(row=3, column=0, pady=10)

    tk.Button(frame, text="🚪 Sair", width=30, height=2,
              bg=CINZA, fg="white", relief="flat",
              command=sair).grid(row=4, column=0, pady=15)

    menu.deiconify()

# ---------- LOGIN ----------
def entrar(event=None):
    usuario = entry_user.get().strip().upper()
    senha = entry_pass.get().strip()

    if usuario in USUARIOS and USUARIOS[usuario] == senha:
        janela.withdraw()
        janela.after(100, lambda: abrir_menu(usuario))
    else:
        messagebox.showerror("Erro", "Usuário ou senha incorretos")
        entry_pass.delete(0, tk.END)

# ---------- JANELA LOGIN ----------
janela = tk.Tk()
janela.withdraw()
janela.title("Anyways V.1.8")
janela.configure(bg="#121212")
janela.resizable(False, False)

try:
    janela.iconbitmap(caminho_recurso(ICONE))
except:
    pass

centralizar_janela(janela, 420, 260)

frame = tk.Frame(janela, bg="#121212")
frame.place(relx=0.5, rely=0.5, anchor="center")

tk.Label(frame, text="LOGIN", font=("Segoe UI", 12, "bold"),
         fg="white", bg="#121212").grid(row=0, column=0, pady=5)

entry_user = tk.Entry(frame, font=("Segoe UI", 12), justify="center",
                      width=25, bg=CINZA, fg="white",
                      insertbackground="white")
entry_user.grid(row=1, column=0, pady=5)

tk.Label(frame, text="SENHA", font=("Segoe UI", 12, "bold"),
         fg="white", bg="#121212").grid(row=2, column=0, pady=5)

entry_pass = tk.Entry(frame, font=("Segoe UI", 12), justify="center",
                      width=25, show="*", bg=CINZA, fg="white",
                      insertbackground="white")
entry_pass.grid(row=3, column=0, pady=5)

tk.Button(frame, text="ENTRAR", width=20, height=2,
          bg=CINZA, fg="white", relief="flat",
          command=entrar).grid(row=4, column=0, pady=15)

janela.bind("<Return>", entrar)

Splash(janela)
janela.mainloop()
