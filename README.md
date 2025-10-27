# class-and-object
# create a class and objectscl
class student:
    def __init__(self,name,rno,phno,sec) :


        self.name=name
        self.rno=rno
        self.phno=phno
        self.sec=sec
#driver code
s1=student("it",20,8096571240,'a')
print("Sec =",s1.sec)

s2=student("cse",22,7680079457,'e')
print("//////////////////////")
print("Sec =",s2.sec)
