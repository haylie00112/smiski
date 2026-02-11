
import turtle as trtl

smi = trtl.Turtle()
smi.speed(00)
# background
smi.pencolor("#091708")
smi.pensize(1000)
smi.goto(-1000,300)
smi.forward(3000)
smi.goto(-1000,00)
smi.forward(3000)
smi.penup()
smi.goto(-1000,-200)
smi.pensize(250)
smi.pencolor("#0D1F0C")
smi.pendown()
smi.forward(2000)
smi.penup()
smi.goto(-1000,-250)
smi.pendown()
smi.forward(2000)
smi.penup()
smi.goto(-1000,-400)
smi.pendown()
smi.forward(2000)

# glow
smi.pensize(50)
smi.pencolor("#1F6A18")
smi.fillcolor("#1F6A18")
radius = 50
smi.begin_fill()
smi.penup()
smi.goto(-55,20)
smi.pendown()
smi.setheading(220)
smi.pendown()
smi.forward(20)
smi.circle(radius,100)
smi.pendown()
smi.setheading(270)
smi.forward(60)
smi.circle(30,30)
smi.setheading(265)
smi.forward(50)
smi.setheading(300)
smi.circle(radius,75 )
smi.setheading(90)
smi.forward(70)
smi.penup()
smi.backward(70)
smi.pendown()
smi.setheading(345)
smi.circle(radius,75 )
smi.setheading(100)
smi.forward(55)
smi.setheading(60)
smi.circle(30,30)
smi.forward(45)
n=0
test=55
while (n<=5):
    smi.setheading(test)
    smi.forward(17)
    n=n+1
    test=test+15

smi.penup()
smi.goto(-55,20)
smi.end_fill()
smi.goto(60,120)
smi.pendown()
smi.begin_fill()
smi.circle(75)
smi.end_fill()
smi.penup()
smi.end_fill()

#draw body
smi.pencolor("#1F6A18")
smi.pensize(5)
smi.fillcolor("#60E55E")


radius = 50
smi.begin_fill()
smi.pensize(5)
smi.penup()
smi.goto(-55,20)
smi.pendown()
smi.setheading(220)
smi.pendown()
smi.forward(20)
smi.circle(radius,100)

x=smi.xcor()
y=smi.ycor()

smi.pendown()
smi.setheading(270)
smi.forward(60)
smi.circle(30,30)
smi.setheading(265)
smi.forward(50)
smi.setheading(300)
smi.circle(radius,75 )
smi.setheading(90)
smi.forward(70)
smi.penup()
smi.backward(70)
smi.pendown()
smi.setheading(345)
smi.circle(radius,75 )
smi.setheading(100)
smi.forward(55)
smi.setheading(60)
smi.circle(30,30)
smi.forward(45)

xo=smi.xcor()
yo=smi.ycor()
n=0
test=55
while (n<=5):
    smi.setheading(test)
    smi.forward(17)
    n=n+1
    test=test+15

smi.penup()
smi.goto(-55,20)
smi.end_fill()



# draw head
smi.goto(60,120)
smi.pendown()
smi.pensize(5)
smi.begin_fill()
smi.circle(75)
smi.end_fill()
smi.penup()

# eyes right
smi.pencolor("#1F6A18")
smi.goto(30,60)
smi.pensize(7)
smi.pendown()
smi.circle(3)
smi.penup()

# eyes left 
smi.goto(-25,90)
smi.pendown()
smi.circle(3)
smi.penup()

# frown
smi.goto(-5,35)
smi.pendown()
smi.setheading(135)
smi.circle(45,35)
smi.penup()
smi.pendown()
smi.setheading(332)
smi.forward(27)
smi.penup()


#arm left
n=0
test=10
smi.goto(x,y)
smi.pensize(5)
smi.pendown()
smi.setheading(0)
smi.forward(15)
smi.circle(40,40)
smi.setheading(10)
smi.forward(30)

smi.pensize(6) 
while (n<=14):
    smi.setheading(test)
    smi.forward(5)
    n=n+1
    test=test+15

test=120
while (n<=10):
    smi.setheading(test)
    smi.forward(5)
    n=n+1
    test= test+10

n=0
test=-10

while (n<=7):
    smi.circle(test,5)
    n=n+1 
    test=test-10

n=0
test=-15

while (n<=2):
    smi.circle(test,25)
    n=n+1 
    test=test-5
smi.penup()

#right arm
smi.goto(xo,yo)
smi.setheading(190)
smi.pensize(5)
n=0
test=180
smi.pendown()
smi.forward(10)
while (n<=4):
    smi.setheading(test)
    smi.forward(11)
    n=n+1 
    test= test-5
smi.circle(45,15)

smi.penup()
smi.goto(0,-55)
smi.setheading(0)
smi.pendown()
smi.pensize(6)
n=0 
test=10
while (n<=7):
    smi.setheading(test)
    smi.forward(5)
    n=n+1
    test=test+10

# movement
import math

# Screen setup
wn = trtl.Screen()
wn.tracer(0)

# White dot
dot = trtl.Turtle()
dot.shape("circle")
dot.color("white")
dot.penup()
dot.speed(0)

angle = 0
radius = 150

def rotate():
    global angle
    
    # Calculate circular position
    x = radius * math.cos(math.radians(angle))
    y = radius * math.sin(math.radians(angle))
    
    dot.goto(x, y)
    
    angle += 2   # rotation speed
    
    wn.update()
    wn.ontimer(rotate, 20)

rotate()
wn.mainloop()

smi.hideturtle()
wn.mainloop()
