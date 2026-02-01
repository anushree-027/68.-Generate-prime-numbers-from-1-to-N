# 68.-Generate-prime-numbers-from-1-to-N
N = int(input("Enter the range: "))

for n in range(2, N + 1):
    for i in range(2, n):
        if n % i == 0:
            break
    else:
        print(n, end=" ")
