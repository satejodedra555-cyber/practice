# practice
def repeat(s):
    def decorator(func):
        def wrapper(a):
            for i in range(s):
                func(a)
        return wrapper
    return decorator

@repeat(10)
def satej(a):
    print(f"hello my name is {a}")

satej("satej")