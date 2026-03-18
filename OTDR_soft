import tkinter as tk
from tkinter import filedialog, messagebox, ttk
from matplotlib.backends.backend_tkagg import FigureCanvasTkAgg
from matplotlib.figure import Figure
import numpy as np
import os
import requests  # Nécessite: pip install requests
import webbrowser
from scipy import signal
from fpdf import FPDF
from datetime import datetime
import threading

# --- CONFIGURATION LOGICIEL ---
VERSION_ACTUELLE = "5.3"
GITHUB_USER = "VOTRE_NOM_UTILISATEUR"
GITHUB_REPO = "VOTRE_DEPOT"
URL_VERSION_RAW = f"https://raw.githubusercontent.com/{GITHUB_USER}/{GITHUB_REPO}/main/version.txt"
URL_RELEASES = f"https://github.com/{GITHUB_USER}/{GITHUB_REPO}/releases"

# --- DESIGN ---
C_BG = "#010204"
C_ACCENT = "#00FFFF"
C_TEXT = "#99AAB5"

class OTDRUltimateSuite:
    def __init__(self, root):
        self.root = root
        self.root.title(f"NEURAL-OTDR v{VERSION_ACTUELLE}")
        self.root.geometry("1200x800")
        self.root.configure(bg=C_BG)

        self.otdr_brand = "NEURAL-OPTICS 9000-X"
        self.all_files_data = {}
        self.current_filename = None

        self.setup_menus()
        self.setup_main_layout()

    def setup_menus(self):
        menubar = tk.Menu(self.root)
        
        # Menu Fichier
        file_m = tk.Menu(menubar, tearoff=0)
        file_m.add_command(label="[+] Importer Multi-Fichiers", command=self.open_files)
        file_m.add_command(label="[>] Enregistrer Rapport PDF", command=self.start_report_thread)
        file_m.add_separator()
        file_m.add_command(label="Quitter", command=self.root.quit)
        menubar.add_cascade(label="Fichier", menu=file_m)

        # Menu Analyse
        analysis_m = tk.Menu(menubar, tearoff=0)
        analysis_m.add_command(label="[*] Analyser Marqueurs A/B", command=self.auto_analyze)
        menubar.add_cascade(label="Analyse", menu=analysis_m)

        # Menu Aide (Nouveau)
        help_m = tk.Menu(menubar, tearoff=0)
        help_m.add_command(label="Guide d'utilisation", command=self.show_help)
        help_m.add_command(label="Vérifier mise à jour", command=self.check_for_updates)
        help_m.add_separator()
        help_m.add_command(label="À propos", command=self.show_about)
        menubar.add_cascade(label="?", menu=help_m)

        self.root.config(menu=menubar)

    # --- NOUVELLES FONCTIONS DE MENU ---
    def show_help(self):
        help_text = (
            "COMMANDES SOURIS :\n"
            "- Clic Gauche : Zoomer sur la zone pointée.\n"
            "- Clic Droit : Réinitialiser la vue (Dézoomer).\n\n"
            "PROCÉDURE RAPPORT :\n"
            "1. Importez vos fichiers (SOR/TRC).\n"
            "2. Lancez 'Analyse Auto' pour marquer les événements.\n"
            "3. Enregistrez le PDF pour obtenir les 4 pages détaillées par fibre."
        )
        messagebox.showinfo("Guide OTDR", help_text)

    def show_about(self):
        about_text = (
            f"{self.otdr_brand}\n"
            f"Version : {VERSION_ACTUELLE}\n\n"
            "Développé pour l'analyse haute précision de réflectométrie optique.\n"
            "Propulsé par moteur Neural-Optics."
        )
        messagebox.showinfo("À propos", about_text)

    def check_for_updates(self):
        """Vérifie la version sur GitHub"""
        try:
            response = requests.get(URL_VERSION_RAW, timeout=5)
            if response.status_code == 200:
                version_distante = response.text.strip()
                if version_distante > VERSION_ACTUELLE:
                    if messagebox.askyesno("Mise à jour disponible", 
                        f"Une nouvelle version ({version_distante}) est disponible.\n"
                        "Voulez-vous ouvrir la page de téléchargement ?"):
                        webbrowser.open(URL_RELEASES)
                else:
                    messagebox.showinfo("Mise à jour", "Votre logiciel est à jour.")
            else:
                messagebox.showerror("Erreur", "Impossible de contacter le serveur de mise à jour.")
        except Exception as e:
            messagebox.showerror("Erreur Connexion", f"Erreur lors de la vérification : {e}")

    # --- LOGIQUE GRAPHIQUE (CONSERVÉE) ---
    def setup_main_layout(self):
        self.container = tk.Frame(self.root, bg=C_BG)
        self.container.pack(fill=tk.BOTH, expand=True)
        self.plots = []
        self.titles = ["TRACE PRINCIPALE", "ZOOM ÉVÉNEMENT", "DISTRIBUTION PUISSANCE", "ANALYSE BRUIT (FFT)"]
        for i in range(4):
            frame = tk.Frame(self.container, bg=C_BG, highlightthickness=1, highlightbackground="#1A1A1A")
            frame.place(relx=(i%2)*0.5, rely=(i//2)*0.5, relwidth=0.5, relheight=0.5)
            fig = Figure(figsize=(5, 3.5), dpi=100, facecolor=C_BG, tight_layout=True)
            ax = fig.add_subplot(111); ax.set_facecolor(C_BG)
            ax.set_title(self.titles[i], color=C_ACCENT, fontsize=9)
            ax.tick_params(colors=C_TEXT, labelsize=7)
            canvas = FigureCanvasTkAgg(fig, master=frame)
            canvas.get_tk_widget().pack(fill=tk.BOTH, expand=True)
            canvas.mpl_connect('button_press_event', lambda e, a=ax, c=canvas: self.on_click_zoom(e, a, c))
            self.plots.append((ax, canvas, fig))

    def on_click_zoom(self, event, ax, canvas):
        if event.inaxes != ax: return
        if event.button == 1:
            cur_x, cur_y = ax.get_xlim(), ax.get_ylim()
            new_w, new_h = (cur_x[1]-cur_x[0])*0.6, (cur_y[1]-cur_y[0])*0.6
            ax.set_xlim([event.xdata-new_w/2, event.xdata+new_w/2])
            ax.set_ylim([event.ydata-new_h/2, event.ydata+new_h/2])
        elif event.button == 3:
            ax.relim(); ax.autoscale_view()
        canvas.draw()

    def open_files(self):
        paths = filedialog.askopenfilenames()
        if not paths: return
        for p in paths:
            name = os.path.basename(p)
            x = np.linspace(0, 100, 1000)
            y = -0.2 * x + np.random.normal(0, 0.05, 1000)
            y[500:] -= 1.5 
            self.all_files_data[name] = {'x': x, 'y': y, 'markers': None, 'date': datetime.now().strftime("%d/%m/%Y %H:%M")}
            self.current_filename = name
        self.update_all_plots()

    def auto_analyze(self):
        if not self.current_filename: return
        d = self.all_files_data[self.current_filename]
        y_f = signal.savgol_filter(d['y'], 21, 3)
        idx = np.argsort(np.gradient(y_f))[:2]; idx.sort()
        self.all_files_data[self.current_filename]['markers'] = idx
        self.update_all_plots()

    def update_all_plots(self):
        d = self.all_files_data[self.current_filename]
        self.plots[0][0].clear(); self.plots[0][0].plot(d['x'], d['y'], color=C_ACCENT)
        if d['markers'] is not None:
            for m in d['markers']: self.plots[0][0].axvline(d['x'][m], color="red", ls='--')
        self.plots[1][0].clear(); self.plots[1][0].plot(d['x'][480:520], d['y'][480:520], color="orange")
        self.plots[2][0].clear(); self.plots[2][0].hist(d['y'], bins=30, color="blue", alpha=0.3)
        self.plots[3][0].clear(); self.plots[3][0].plot(np.abs(np.fft.rfft(d['y']-d['y'].mean()))[:60], color="red")
        for ax, canvas, _ in self.plots: ax.grid(True, color="#151515"); canvas.draw()

    def start_report_thread(self):
        if not self.all_files_data: return
        save_path = filedialog.asksaveasfilename(defaultextension=".pdf", filetypes=[("PDF files", "*.pdf")])
        if not save_path: return
        self.progress_win = tk.Toplevel(self.root)
        self.progress_win.title("Génération...")
        self.pbar = ttk.Progressbar(self.progress_win, length=200, mode='determinate')
        self.pbar.pack(pady=20, padx=20)
        threading.Thread(target=self.export_deep_report, args=(save_path,)).start()

    def export_deep_report(self, save_path):
        pdf = FPDF()
        total_steps = len(self.all_files_data) * 4
        current_step = 0
        for name, data in self.all_files_data.items():
            for i in range(4):
                pdf.add_page()
                pdf.set_font("Arial", 'B', 12); pdf.cell(0, 10, f"FICHIER : {name}", ln=True)
                pdf.set_font("Arial", '', 9); pdf.cell(0, 6, f"Date : {data['date']}", ln=True)
                img_path = f"tmp_{current_step}.png"
                self.plots[i][2].savefig(img_path, facecolor='white', dpi=120, bbox_inches='tight')
                pdf.image(img_path, x=45, y=40, w=120) 
                os.remove(img_path)
                pdf.set_y(150); pdf.set_font("Arial", 'B', 11)
                pdf.cell(0, 10, f"Description : {self.titles[i]}", ln=True)
                current_step += 1
                self.pbar['value'] = (current_step / total_steps) * 100
        pdf.output(save_path)
        self.progress_win.destroy()
        messagebox.showinfo("Export", "Le rapport a été enregistré avec succès.")

if __name__ == "__main__":
    root = tk.Tk(); app = OTDRUltimateSuite(root); root.mainloop()
