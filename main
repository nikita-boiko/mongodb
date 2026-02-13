from pymongo import MongoClient
from pymongo.errors import ConnectionFailure
try:
    client = MongoClient("mongodb://localhost:27017/")
    database = client["university"]
    collection = database["students"]
    print("Подключение установлено успешно")
except ConnectionFailure as error:
    print(f"Ошибка подключения: {error}")
    
# Добавление одного документа
student_data = {
    "name": "Иванов Иван",
    "group": "1",
    "grades": [4, 5, 4]
}
insert_result = collection.insert_one(student_data)
# Добавление нескольких документов
students_list = [
    {"name": "Петрова Анна", "group": "2"},
    {"name": "Сидоров Дмитрий", "group": "1"}
]
collection.insert_many(students_list)
print(student)

# Поиск одного документа
student = collection.find_one({"name": "Иванов Иван"})
# Поиск с условием
good_students = collection.find({"grades": {"$gt": 4}})
# Поиск с проекцией
student_names = collection.find(
    {"group": "1"}, 
    {"name": 1, "_id": 0}
) 
print(student)
print(list(good_students))
print(list(student_names))

# Простой индекс
collection.create_index("name")
# Составной индекс
collection.create_index([("group", 1), ("grades", -1)])
# Уникальный индекс
collection.create_index("student_id", unique=True)

pipeline = [
    {"$match": {"group": "1"}},
    {"$unwind": "$grades"},
    {"$group": {
        "_id": "$name",
        "average_grade": {"$avg": "$grades"}
    }},
    {"$sort": {"average_grade": -1}}
]
results = collection.aggregate(pipeline)
for item in results:
    print(f"{item['_id']}: {item['average_grade']:.2f}")

