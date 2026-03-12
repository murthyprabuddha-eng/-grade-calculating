# -grade-calculating
#grade calculator 
marks=int(input("enter your marks: "))
if marks>=90:
    print("congratulation you got grade A")
elif marks>=75 and marks<90:
    print("good try you got grade B")
elif marks>=50 and marks<75:
    print("good try you got grade c")
elif marks>=35 and marks<50:
    print(" you passed with  grade D")
else:
    print("better luck next time")
