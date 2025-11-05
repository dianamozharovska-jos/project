# project

while True:
    try:
        n = int(input("Введіть кількість розділів (до 20): "))
        if 0 < n <= 20:
            break
        else:
            print("Кількість має бути від 1 до 20.")
    except ValueError:
        print("Введіть ціле число!")


sections = []
for i in range(n):
    name = input(f"Введіть назву розділу №{i+1}: ").strip()
    sections.append(name)


sections = list(set(sections))


print("\nОберіть метод сортування:")
print("1 - за алфавітом (A → Я)")
print("2 - у зворотному порядку (Я → A)")
print("3 - за довжиною назви")

method = input("Ваш вибір (1/2/3): ")


if method == "1":
    sections.sort()
elif method == "2":
    sections.sort(reverse=True)
elif method == "3":
    sections.sort(key=len)
else:
    print(" Невірний вибір, використано стандартне сортування за алфавітом.")
    sections.sort()


print("\nВідсортовані розділи:")
for i, name in enumerate(sections, start=1):
    print(f"{i}. {name}")
