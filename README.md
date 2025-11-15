# 32
code10
def G(n):
    if n < 10:
        return 2 * n
    result = 0
    while n >= 10:
        result += 1
        n -= 2
    return result + 2 * n
def F(n):
    return 2 * (G(n - 3) + 8)
print(F(15548))
