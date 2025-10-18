import math
class circle:
# intialize the circle object with a given radius 
def_init_(self, radius);
self.radius = radius
def calulation_circle_area(self):
return math.pi * self.radius**2
radius = float(input("Input the radius of the circle: "))
c1 = circle(radius)
area =c1.calculate_circle_area()
print("Area of the circle: ", area)
