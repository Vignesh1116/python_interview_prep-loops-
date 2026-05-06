# Print numbers from 1 to 100 

for i in range(1,101):
    print(i)
    
# Print numbers from 100 to 1

for i in range(100,0,-1):
    print(i)
    
# Print even numbers from 1 to 100

for i in range(2,101,2):
    print(i)
    
# Print odd numbers from 1 to 100

for i in range(1,100,2):
    print(i)
    
# Find sum of numbers from 1 to N

n=int(input("Enter the number:"))
total=0

for i in range(1,n+1):
    total=total+i
    
print(total)   

# Print multiplication table of a number

n=int(input("Enter the number:"))

for i in range(1,11):
    print(i,"X",n,"=",n*i)
    
# Count how many numbers are divisible by 3 between 1–100

count = 0

for i in range(1,101):
    if i%3 == 0:
        count=count+1
print(count)        
