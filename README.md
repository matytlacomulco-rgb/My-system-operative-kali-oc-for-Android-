# My-system-operative-kali-oc-for-Android-
App for system pydroid 4

import os
import datetime
import webbrowser
from kivy.app import App
from kivy.uix.floatlayout import FloatLayout
from kivy.uix.button import Button
from kivy.uix.label import Label
from kivy.uix.textinput import TextInput
from kivy.uix.image import Image
from kivy.uix.popup import Popup
from kivy.clock import Clock
from kivy.animation import Animation
from kivy.core.window import Window

Window.clearcolor = (0.05, 0.05, 0.1, 1)
DEFAULT_BG = 'https://i.imgur.com/Ez7O4aL.jpeg'

# --- Ventanas arrastrables ---
class WindowApp(FloatLayout):
    def __init__(self, title="Ventana", content=None, width=700, height=500, **kwargs):
        super().__init__(**kwargs)
        self.size_hint = (None, None)
        self.size = (width, height)
        self.pos = (-800, 100)
        self.title_bar = FloatLayout(size_hint=(1, None), height=40)
        self.add_widget(self.title_bar)
        self.label = Label(text=title, size_hint=(0.8,1), pos_hint={'x':0.05,'y':0}, font_size=20)
        self.title_bar.add_widget(self.label)
        self.close_btn = Button(text="✕", size_hint=(0.15,1), pos_hint={'x':0.85,'y':0})
        self.close_btn.bind(on_release=self.close_window)
        self.title_bar.add_widget(self.close_btn)
        self.inner_close_btn = Button(text="Cerrar", size_hint=(0.3,0.1), pos_hint={'x':0.35,'y':0.05})
        self.inner_close_btn.bind(on_release=self.close_window)
        self.add_widget(self.inner_close_btn)
        if content:
            content.size_hint = (1, None)
            content.height = self.height - 80
            content.pos_hint = {'x':0,'y':0.15}
            self.add_widget(content)
        self.dragging = False
        self.title_bar.bind(on_touch_down=self.start_drag, on_touch_move=self.on_drag, on_touch_up=self.stop_drag)
        Animation(x=50, d=0.5, t='out_back').start(self)

    def start_drag(self, widget, touch):
        if self.title_bar.collide_point(*touch.pos):
            self.dragging = True
            self._offset = (touch.x - self.x, touch.y - self.y)
            return True

    def on_drag(self, widget, touch):
        if self.dragging:
            self.pos = (touch.x - self._offset[0], touch.y - self._offset[1])
            return True

    def stop_drag(self, widget, touch):
        self.dragging = False

    def close_window(self, instance):
        anim = Animation(x=-800, d=0.4, t='in_back')
        anim.bind(on_complete=lambda *args: self.parent.remove_widget(self))
        anim.start(self)

# --- Navegador usando webbrowser ---
class KaliBrowser(FloatLayout):
    def __init__(self, **kwargs):
        super().__init__(**kwargs)
        self.url_input = TextInput(text='https://www.google.com', size_hint=(0.7,0.1), pos_hint={'x':0.05,'y':0.9}, font_size=20)
        self.add_widget(self.url_input)
        self.go_btn = Button(text='Ir', size_hint=(0.2,0.1), pos_hint={'x':0.76,'y':0.9}, font_size=20)
        self.go_btn.bind(on_release=self.load_url)
        self.add_widget(self.go_btn)
        self.info = Label(text='Se abrirá en navegador del sistema', size_hint=(1,0.8), pos_hint={'x':0,'y':0.05}, font_size=18)
        self.add_widget(self.info)

    def load_url(self, instance):
        url = self.url_input.text.strip()
        if not url.startswith('http'):
            url = 'http://' + url
        webbrowser.open(url)

# --- Escritorio ---
class KaliOCDesktop(FloatLayout):
    def __init__(self, **kwargs):
        super().__init__(**kwargs)
        self.bg = Image(source=DEFAULT_BG, allow_stretch=True, keep_ratio=False)
        self.add_widget(self.bg)

        self.taskbar = FloatLayout(size_hint=(1,0.08), pos_hint={'x':0,'y':0})
        self.add_widget(self.taskbar)
        self.clock = Label(text='', size_hint=(0.2,1), pos=(Window.width-150,0), font_size=24)
        self.taskbar.add_widget(self.clock)
        Clock.schedule_interval(self.update_clock,1)

        self.menu_btn = Button(text='≡ Menú', size=(220,70), pos=(10,5), font_size=28)
        self.menu_btn.bind(on_release=self.toggle_menu)
        self.taskbar.add_widget(self.menu_btn)

        self.menu_box = FloatLayout(size=(300,500), pos=(-300,150))
        self.add_widget(self.menu_box)
        self.create_menu_buttons()
        self.menu_open = False
        Clock.schedule_once(self.show_tutorial, 0.5)

    def update_clock(self, dt):
        self.clock.text = datetime.datetime.now().strftime("%H:%M:%S")

    def toggle_menu(self, instance):
        if self.menu_open:
            Animation(x=-self.menu_box.width, d=0.4, t='in_back').start(self.menu_box)
            self.menu_open = False
        else:
            Animation(x=10, d=0.5, t='out_back').start(self.menu_box)
            self.menu_open = True

    def create_menu_buttons(self):
        apps = [
            ('🌐 Navegador', self.open_browser),
            ('📝 Bloc de Notas', self.open_notes),
            ('🧮 Calculadora', self.open_calc),
            ('>_ Terminal', self.open_terminal)
        ]
        for i,(name,func) in enumerate(apps):
            btn = Button(text=name, size_hint=(0.9,0.12), pos_hint={'x':0.05,'y':0.75 - i*0.14}, font_size=22)
            btn.bind(on_release=lambda x, f=func: (f(None), self.toggle_menu(None)))
            self.menu_box.add_widget(btn)

    def show_tutorial(self, dt):
        tutorial_text = """Bienvenido a Kali OC!

- Haz click en '≡ Menú' para abrir aplicaciones.
- Cada ventana tiene botón 'Cerrar' para cerrarla.
- Terminal: pwd, ls, echo.
- Navegador abre URLs en navegador del sistema."""
        popup = Popup(title='🛈 Tutorial Inicial', content=Label(text=tutorial_text, font_size=20), size_hint=(0.9,0.6))
        popup.open()

    # --- Apps ---
    def open_browser(self, instance):
        content = KaliBrowser()
        win = WindowApp(title='🌐 Kali Navegador', content=content)
        self.add_widget(win)

    def open_notes(self, instance):
        content = TextInput(hint_text='Escribe aquí...', multiline=True, font_size=20)
        win = WindowApp(title='📝 Bloc de Notas', content=content)
        self.add_widget(win)

    def open_calc(self, instance):
        content = FloatLayout()
        display = TextInput(text='', size_hint=(1,0.2), pos_hint={'x':0,'y':0.8}, readonly=True, font_size=24)
        content.add_widget(display)
        buttons = [
            ('7',(0,0.6)),('8',(0.25,0.6)),('9',(0.5,0.6)),('/',(0.75,0.6)),
            ('4',(0,0.4)),('5',(0.25,0.4)),('6',(0.5,0.4)),('*',(0.75,0.4)),
            ('1',(0,0.2)),('2',(0.25,0.2)),('3',(0.5,0.2)),('-',(0.75,0.2)),
            ('0',(0,0)),('.',(0.25,0)),('=',(0.5,0)),('+',(0.75,0))
        ]
        def btn_press(instance):
            if instance.text=='=':
                try: display.text=str(eval(display.text))
                except: display.text='Error'
            else:
                display.text+=instance.text
        for text,posi in buttons:
            btn = Button(text=text, size_hint=(0.25,0.2), pos_hint={'x':posi[0],'y':posi[1]}, font_size=22)
            btn.bind(on_release=btn_press)
            content.add_widget(btn)
        win = WindowApp(title='🧮 Calculadora', content=content)
        self.add_widget(win)

    def open_terminal(self, instance):
        box = FloatLayout()
        input_cmd = TextInput(text='', multiline=False, size_hint=(0.8,0.1), pos_hint={'x':0.1,'y':0.85}, font_size=22)
        box.add_widget(input_cmd)
        output_box = TextInput(text='', readonly=True, size_hint=(1,0.7), pos_hint={'x':0,'y':0}, font_size=20)
        box.add_widget(output_box)

        def run_cmd(inst):
            cmd = input_cmd.text.strip()
            if cmd == 'pwd':
                output_box.text = os.getcwd()
            elif cmd == 'ls':
                output_box.text = '\n'.join(os.listdir(os.getcwd()))
            elif cmd.startswith('echo '):
                output_box.text = cmd[5:]
            else:
                output_box.text = f"Comando '{cmd}' no reconocido"

        go_btn = Button(text='Ejecutar', size_hint=(0.2,0.1), pos_hint={'x':0.8,'y':0.85}, font_size=20)
        go_btn.bind(on_release=run_cmd)
        box.add_widget(go_btn)

        win = WindowApp(title='>_ Terminal', content=box)
        self.add_widget(win)

# --- App principal ---
class KaliOCApp(App):
    def build(self):
        self.title = "Kali OC PRO"
        return KaliOCDesktop()

if __name__ == '__main__':
    KaliOCApp().run()
