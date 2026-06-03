import tkinter as tk


class BlackCalculator:

    def __init__(self, root):
        self.root = root
        self.root.title("Schwarzer Taschenrechner")
        self.root.geometry("350x500")
        self.root.configure(bg="#0a0a0a")  # Tiefschwarzer Hintergrund

        self.expression = ""

        # Display-Variable
        self.display_var = tk.StringVar(value="0")

        # Display erstellen
        self.create_display()

        # Tasten-Layout definieren
        self.create_buttons()

    def create_display(self):
        # Das Display (Dunkelgrau/Schwarz mit weißer Schrift)
        display = tk.Entry(
            self.root,
            textvariable=self.display_var,
            font=("Helvetica", 24),
            bd=0,
            bg="#1a1a1a",
            fg="#ffffff",
            justify="right",
            insertbackground="white",
        )
        display.pack(expand=True, fill="both", padx=10, pady=20)

    def create_buttons(self):
        # Container für die Tasten
        button_frame = tk.Frame(self.root, bg="#0a0a0a")
        button_frame.pack(expand=True, fill="both", padx=10, pady=10)

        # Konfiguration der Tasten (Text, Reihe, Spalte, Typ für Farbe)
        buttons = [
            ("C", 0, 0, "func"),
            ("⌫", 0, 1, "func"),
            ("%", 0, 2, "func"),
            ("/", 0, 3, "oper"),
            ("7", 1, 0, "num"),
            ("8", 1, 1, "num"),
            ("9", 1, 2, "num"),
            ("*", 1, 3, "oper"),
            ("4", 2, 0, "num"),
            ("5", 2, 1, "num"),
            ("6", 2, 2, "num"),
            ("-", 2, 3, "oper"),
            ("1", 3, 0, "num"),
            ("2", 3, 1, "num"),
            ("3", 3, 2, "num"),
            ("+", 3, 3, "oper"),
            ("0", 4, 0, "num"),
            (".", 4, 1, "num"),
            ("=", 4, 2, "equal"),  # Nimmt später 2 Spalten ein
        ]

        # Raster (Grid) konfigurieren, damit die Tasten mitskalieren
        for i in range(5):
            button_frame.rowconfigure(i, weight=1)
        for i in range(4):
            button_frame.columnconfigure(i, weight=1)

        # Tasten dynamisch erstellen und stylen
        for text, row, col, btn_type in buttons:
            # Farb-Styling je nach Typ
            if btn_type == "num":
                bg_color, fg_color, active_bg = (
                    "#262626",
                    "#ffffff",
                    "#333333",
                )  # Dunkelgrau
            elif btn_type == "oper":
                bg_color, fg_color, active_bg = (
                    "#ff9f0a",
                    "#ffffff",
                    "#cc7f08",
                )  # Orange
            elif btn_type == "func":
                bg_color, fg_color, active_bg = (
                    "#a5a5a5",
                    "#000000",
                    "#8e8e8e",
                )  # Hellgrau
            elif btn_type == "equal":
                bg_color, fg_color, active_bg = (
                    "#248a3d",
                    "#ffffff",
                    "#1e7032",
                )  # Grün

            # Button-Aktion zuweisen
            action = lambda x=text: self.on_button_click(x)

            btn = tk.Button(
                button_frame,
                text=text,
                bg=bg_color,
                fg=fg_color,
                font=("Helvetica", 14, "bold"),
                bd=0,
                activebackground=active_bg,
                activeforeground=fg_color,
                command=action,
            )

            # Das '='-Zeichen soll sich über zwei Spalten erstrecken
            if text == "=":
                btn.grid(row=row, column=col, columnspan=2, sticky="nsew", padx=4, pady=4)
            else:
                btn.grid(row=row, column=col, sticky="nsew", padx=4, pady=4)

    def on_button_click(self, char):
        if char == "C":
            self.expression = ""
            self.display_var.set("0")
        elif char == "⌫":
            self.expression = self.expression[:-1]
            self.display_var.set(self.expression if self.expression else "0")
        elif char == "=":
            try:
                # Berechnen und direkt runden, falls nötig
                result = eval(self.expression)
                if isinstance(result, float) and result.is_integer():
                    result = int(result)
                self.expression = str(result)
                self.display_var.set(self.expression)
            except:
                self.display_var.set("Fehler")
                self.expression = ""
        else:
            # Verhindert, dass am Anfang unschöne Nullen stehen
            if self.expression == "" and char in "0123456789.":
                if char == ".":
                    self.expression = "0."
                else:
                    self.expression = char
            else:
                self.expression += str(char)

            self.display_var.set(self.expression)


# Programm starten
if __name__ == "__main__":
    root = tk.Tk()
    app = BlackCalculator(root)
    root.mainloop()
