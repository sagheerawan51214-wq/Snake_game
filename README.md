# Snake_game
#SImple snake game bignner friendly python code. Easy to understand.
import tkinter
import random
from faulthandler import cancel_dump_traceback_later

ROWS = 25
COLS = 25
TITLE_SIZE = 25
window_width = TITLE_SIZE * COLS
window_height = TITLE_SIZE * COLS
class Tile:
    def __init__(self,x,y):
        self.x = x
        self.y = y
#game window

window = tkinter.Tk()
window.title("Snake")
window.resizable(False, False)
Canvas=tkinter.Canvas(window, width=window_width, height=window_height,bg="blue",borderwidth=0,)
Canvas.pack()
window.update()
#centre the window
window_height = window.winfo_height()
window_width = window.winfo_width()
screen_width = window.winfo_screenwidth()
screen_height = window.winfo_screenheight()
window_x = int((screen_width / 2) - (window_width / 2))
window_y = int((screen_height / 2) - (window_height / 2))
window.geometry("%dx%d+%d+%d" % (window_width, window_height, window_x, window_y))
#initialize game
snake=Tile(5*TITLE_SIZE,5*TITLE_SIZE)
food=Tile(10*TITLE_SIZE,10*TITLE_SIZE)
snake_body=[]
velocityX=0
velocityY=0
def change_direction(e):
            global velocityX, velocityY
            if e.keysym == "Up" and velocityY != 1:
                velocityX = 0
                velocityY = -1
            elif e.keysym == "Down" and velocityY != -1:
                velocityX = 0
                velocityY = 1
            elif e.keysym == "Left" and velocityX != 1:
                velocityX = -1
                velocityY = 0
            elif e.keysym == "Right" and velocityX != -1:
                velocityX = 1
                velocityY = 0


def move():
    global snake
    if snake.x == food.x and snake.y == food.y:
        snake_body.append(Tile(food.x,food.y))
        food.x=random.randint(0,COLS-1)*TITLE_SIZE
        food.y=random.randint(0,ROWS-1)*TITLE_SIZE
    snake.x += velocityX * TITLE_SIZE
    snake.y += velocityY * TITLE_SIZE
def draw():
    move()
    Canvas.delete("all")
    global snake
    Canvas.create_rectangle(food.x,food.y,food.x + TITLE_SIZE,food.y + TITLE_SIZE,fill="Red")

    Canvas.create_rectangle(snake.x,snake.y,snake.x + TITLE_SIZE,snake.y + TITLE_SIZE,fill="black")
    window.after(100,draw)
    for tile in snake_body:
        Canvas.create_rectangle(tile.x,tile.y,tile.x + TITLE_SIZE,tile.y + TITLE_SIZE,fill="red")

draw()
window.bind("<KeyRelease>",change_direction)
window.mainloop()

