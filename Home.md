import serial
import tkinter 
import cv2
import PIL.Image, PIL.ImageTk

message1 = '1'
message0 = '0'
#arduinoData = serial.Serial('COM4', 9600) # Establish the connection on a specific port
right = '0'
left= '1'
up = '2'
down = '3'
laser_message = '4'
fire_message = '5'

video_source=0

class MyVideoCapture:
 def __init__(self, video_source=0):
     # Open the video source
     self.vid = cv2.VideoCapture(video_source)
     if not self.vid.isOpened():
         raise ValueError("Unable to open video source", video_source)
         # Get video source width and height
     self.width = self.vid.get(cv2.CAP_PROP_FRAME_WIDTH)
     self.height = self.vid.get(cv2.CAP_PROP_FRAME_HEIGHT)


vid=MyVideoCapture(video_source)

def move_up(): 
    arduinoData.write(up.encode()) 
    print(up.encode())
def move_down():
    arduinoData.write(down.encode())
    print(down.encode())
def move_left(): 
    arduinoData.write(left.encode()) 
    print(left.encode())
def move_right():
    arduinoData.write(right.encode())
    print(right.encode())
def Laser():
    arduinoData.write(laser_message.encode())
    print(laser_message.encode())
def Fire():
    arduinoData.write(fire_message.encode())
    print(fire_message.encode())
def Identify():
    shape_target = entryShape.get()
    color_target = entryColor.get()
    print(shape_target)
    print(color_target)
def update():
     # Get a frame from the video source
     ret, frame = self.vid.get_frame()

     if ret:
         photo = PIL.ImageTk.PhotoImage(image = PIL.Image.fromarray(frame))
         canvas.create_image(0, 0, image = self.photo, anchor = tkinter.NW)

     window.after(delay, update)



gui_window = tkinter.Tk()
    
Button =tkinter.Button
Entry =tkinter.Entry
Label=tkinter.Label
Canvas = tkinter.Canvas


cameraCanvas= Canvas(gui_window, width = vid.width, height = vid.height)
cameraCanvas.grid(row=1, column=3)

MyButton1 = Button(gui_window, text="LEFT", command=move_left, width=10)
MyButton1.grid(row=3, column=1)


MyButton2 = Button(gui_window, text="UP", command=move_up ,width=10)
MyButton2.grid(row=2, column=2)

MyButton3 = Button(gui_window, text="DOWN", command=move_down ,width=10)
MyButton3.grid(row=3, column=2, pady=(0,60))


MyButton4 = Button(gui_window, text="RIGHT", command=move_right ,width=10)
MyButton4.grid(row=3, column=3, padx=(0,100))


MyButton5 = Button(gui_window, text="FIRE",command = Fire, width=10, bg= "red")
MyButton5.grid(row=2, column=5)

MyButton6 = Button(gui_window, text="LASER",command = Laser, width=10)
MyButton6.grid(row=4, column=5)

shapeLabel=Label(gui_window,text='Enter Shape to target')
shapeLabel.grid(row=5, column=2)

entryShape = Entry(gui_window, width=30)
entryShape.grid(row=6, column=2, pady=(0,15))

colorLabel=Label(gui_window,text='Enter Color to target')
colorLabel.grid(row=7, column=2)

entryColor = Entry(gui_window, width=30)
entryColor.grid(row=8, column=2, pady=(0,15))

MyButton7 = Button(gui_window, text="SUBMIT",command = Identify, width=10)
MyButton7.grid(row=9, column=2)


MyButton4 = Button(gui_window, text="RIGHT", command=move_right ,width=10)
MyButton4.grid(row=2, column=3, padx=(0,100))
MyButton4.bind("<ButtonPress>", move_right)

MyButton5 = Button(gui_window, text="FIRE", width=10)
MyButton5.grid(row=1, column=5)

MyButton6 = Button(gui_window, text="LASER", width=10)
MyButton6.grid(row=3, column=5)

delay = 15
update()


gui_window.mainloop()



input ("press enter to exit") 