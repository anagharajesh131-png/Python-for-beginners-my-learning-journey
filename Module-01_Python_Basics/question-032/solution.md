def fib(n):

    if n==0:
        return 0

    elif n==1:
        return 1

    else:
        return fib(n-1) + fib(n-2)

k = int(input("How many fibonacci numbers do you want?  "))

for i in range(k):
    print(fib(i))

    
