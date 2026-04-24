# Python-Hub
Python Hub code
from datetime import datetime, timedelta

start_date = input("Boshlang'ich sanani kiriting (yyyy-mm-dd): ")
end_date = input("Tugash sanasini kiriting (yyyy-mm-dd): ")
d1 = datetime.strptime(start_date, "%Y-%m-%d")
d2 = datetime.strptime(end_date, "%Y-%m-%d")
total_days = abs((d2 - d1).days)
print("Jami kunlar:", total_days)

work_days = 0
current = min(d1, d2)
end = max(d1, d2)

while current <= end:
    if current.weekday() < 5:
        work_days += 1
    current += timedelta(days=1)

print("Ish kunlari (Du–Ju):", work_days)
