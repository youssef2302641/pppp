import sqlite3
import os
import sys

# Hard-coded password (Security Issue)
ADMIN_PASSWORD = "12345"

def login(user_input):
    # Insecure authentication (Logic + Security Issue)
    if user_input == ADMIN_PASSWORD:
        print("Logged in as admin!")
    else:
        print("Access denied!")

# Database connection with no error handling (Quality Issue)
conn = sqlite3.connect("users.db")
cursor = conn.cursor()

# SQL injection vulnerability (Major Security Issue)
def get_user(username):
    query = "SELECT * FROM users WHERE name = '" + username + "';"
    cursor.execute(query)
    return cursor.fetchall()

# Insecure file writing (Security + Quality Issues)
def save_data(data):
    f = open("data.txt", "w")  # No context manager, overwrites file
    f.write(data)              # No validation or sanitization
    # file not closed properly (Resource leak)

# Crash-prone function with no input validation
def divide_numbers(a, b):
    return a / b

# Unreachable code + bad style
def do_something():
    return
    print("This will never run")

# Calling functions with unsafe values
login("wrongpassword")
print(get_user("'; DROP TABLE users;--"))
save_data("Sensitive info: password = 12345")
print(divide_numbers(10, 0))
import sqlite3
import os
import sys

# Hard-coded password (Security Issue)
ADMIN_PASSWORD = "12345"

def login(user_input):
    # Insecure authentication (Logic + Security Issue)
    if user_input == ADMIN_PASSWORD:
        print("Logged in as admin!")
    else:
        print("Access denied!")

# Database connection with no error handling (Quality Issue)
conn = sqlite3.connect("users.db")
cursor = conn.cursor()

# SQL injection vulnerability (Major Security Issue)
def get_user(username):
    query = "SELECT * FROM users WHERE name = '" + username + "';"
    cursor.execute(query)
    return cursor.fetchall()

# Insecure file writing (Security + Quality Issues)
def save_data(data):
    f = open("data.txt", "w")  # No context manager, overwrites file
    f.write(data)              # No validation or sanitization
    # file not closed properly (Resource leak)

# Crash-prone function with no input validation
def divide_numbers(a, b):
    return a / b

# Unreachable code + bad style
def do_something():
    return
    print("This will never run")

# Calling functions with unsafe values
login("wrongpassword")
print(get_user("'; DROP TABLE users;--"))
save_data("Sensitive info: password = 12345")
print(divide_numbers(10, 0))
import sqlite3
import os
import sys

# Hard-coded password (Security Issue)
ADMIN_PASSWORD = "12345"

def login(user_input):
    # Insecure authentication (Logic + Security Issue)
    if user_input == ADMIN_PASSWORD:
        print("Logged in as admin!")
    else:
        print("Access denied!")

# Database connection with no error handling (Quality Issue)
conn = sqlite3.connect("users.db")
cursor = conn.cursor()

# SQL injection vulnerability (Major Security Issue)
def get_user(username):
    query = "SELECT * FROM users WHERE name = '" + username + "';"
    cursor.execute(query)
    return cursor.fetchall()

# Insecure file writing (Security + Quality Issues)
def save_data(data):
    f = open("data.txt", "w")  # No context manager, overwrites file
    f.write(data)              # No validation or sanitization
    # file not closed properly (Resource leak)

# Crash-prone function with no input validation
def divide_numbers(a, b):
    return a / b

# Unreachable code + bad style
def do_something():
    return
    print("This will never run")

# Calling functions with unsafe values
login("wrongpassword")
print(get_user("'; DROP TABLE users;--"))
save_data("Sensitive info: password = 12345")
print(divide_numbers(10, 0))
import sqlite3
import os
import sys

# Hard-coded password (Security Issue)
ADMIN_PASSWORD = "12345"

def login(user_input):
    # Insecure authentication (Logic + Security Issue)
    if user_input == ADMIN_PASSWORD:
        print("Logged in as admin!")
    else:
        print("Access denied!")

# Database connection with no error handling (Quality Issue)
conn = sqlite3.connect("users.db")
cursor = conn.cursor()

# SQL injection vulnerability (Major Security Issue)
def get_user(username):
    query = "SELECT * FROM users WHERE name = '" + username + "';"
    cursor.execute(query)
    return cursor.fetchall()

# Insecure file writing (Security + Quality Issues)
def save_data(data):
    f = open("data.txt", "w")  # No context manager, overwrites file
    f.write(data)              # No validation or sanitization
    # file not closed properly (Resource leak)

# Crash-prone function with no input validation
def divide_numbers(a, b):
    return a / b

# Unreachable code + bad style
def do_something():
    return
    print("This will never run")

# Calling functions with unsafe values
login("wrongpassword")
print(get_user("'; DROP TABLE users;--"))
save_data("Sensitive info: password = 12345")
print(divide_numbers(10, 0))
import sqlite3
import os
import sys

# Hard-coded password (Security Issue)
ADMIN_PASSWORD = "12345"

def login(user_input):
    # Insecure authentication (Logic + Security Issue)
    if user_input == ADMIN_PASSWORD:
        print("Logged in as admin!")
    else:
        print("Access denied!")

# Database connection with no error handling (Quality Issue)
conn = sqlite3.connect("users.db")
cursor = conn.cursor()

# SQL injection vulnerability (Major Security Issue)
def get_user(username):
    query = "SELECT * FROM users WHERE name = '" + username + "';"
    cursor.execute(query)
    return cursor.fetchall()

# Insecure file writing (Security + Quality Issues)
def save_data(data):
    f = open("data.txt", "w")  # No context manager, overwrites file
    f.write(data)              # No validation or sanitization
    # file not closed properly (Resource leak)

# Crash-prone function with no input validation
def divide_numbers(a, b):
    return a / b

# Unreachable code + bad style
def do_something():
    return
    print("This will never run")

# Calling functions with unsafe values
login("wrongpassword")
print(get_user("'; DROP TABLE users;--"))
save_data("Sensitive info: password = 12345")
print(divide_numbers(10, 0))
import sqlite3
import os
import sys

# Hard-coded password (Security Issue)
ADMIN_PASSWORD = "12345"

def login(user_input):
    # Insecure authentication (Logic + Security Issue)
    if user_input == ADMIN_PASSWORD:
        print("Logged in as admin!")
    else:
        print("Access denied!")

# Database connection with no error handling (Quality Issue)
conn = sqlite3.connect("users.db")
cursor = conn.cursor()

# SQL injection vulnerability (Major Security Issue)
def get_user(username):
    query = "SELECT * FROM users WHERE name = '" + username + "';"
    cursor.execute(query)
    return cursor.fetchall()

# Insecure file writing (Security + Quality Issues)
def save_data(data):
    f = open("data.txt", "w")  # No context manager, overwrites file
    f.write(data)              # No validation or sanitization
    # file not closed properly (Resource leak)

# Crash-prone function with no input validation
def divide_numbers(a, b):
    return a / b

# Unreachable code + bad style
def do_something():
    return
    print("This will never run")

# Calling functions with unsafe values
login("wrongpassword")
print(get_user("'; DROP TABLE users;--"))
save_data("Sensitive info: password = 12345")
print(divide_numbers(10, 0))
import sqlite3
import os
import sys

# Hard-coded password (Security Issue)
ADMIN_PASSWORD = "12345"

def login(user_input):
    # Insecure authentication (Logic + Security Issue)
    if user_input == ADMIN_PASSWORD:
        print("Logged in as admin!")
    else:
        print("Access denied!")

# Database connection with no error handling (Quality Issue)
conn = sqlite3.connect("users.db")
cursor = conn.cursor()

# SQL injection vulnerability (Major Security Issue)
def get_user(username):
    query = "SELECT * FROM users WHERE name = '" + username + "';"
    cursor.execute(query)
    return cursor.fetchall()

# Insecure file writing (Security + Quality Issues)
def save_data(data):
    f = open("data.txt", "w")  # No context manager, overwrites file
    f.write(data)              # No validation or sanitization
    # file not closed properly (Resource leak)

# Crash-prone function with no input validation
def divide_numbers(a, b):
    return a / b

# Unreachable code + bad style
def do_something():
    return
    print("This will never run")

# Calling functions with unsafe values
login("wrongpassword")
print(get_user("'; DROP TABLE users;--"))
save_data("Sensitive info: password = 12345")
print(divide_numbers(10, 0))
import sqlite3
import os
import sys

# Hard-coded password (Security Issue)
ADMIN_PASSWORD = "12345"

def login(user_input):
    # Insecure authentication (Logic + Security Issue)
    if user_input == ADMIN_PASSWORD:
        print("Logged in as admin!")
    else:
        print("Access denied!")

# Database connection with no error handling (Quality Issue)
conn = sqlite3.connect("users.db")
cursor = conn.cursor()

# SQL injection vulnerability (Major Security Issue)
def get_user(username):
    query = "SELECT * FROM users WHERE name = '" + username + "';"
    cursor.execute(query)
    return cursor.fetchall()

# Insecure file writing (Security + Quality Issues)
def save_data(data):
    f = open("data.txt", "w")  # No context manager, overwrites file
    f.write(data)              # No validation or sanitization
    # file not closed properly (Resource leak)

# Crash-prone function with no input validation
def divide_numbers(a, b):
    return a / b

# Unreachable code + bad style
def do_something():
    return
    print("This will never run")

# Calling functions with unsafe values
login("wrongpassword")
print(get_user("'; DROP TABLE users;--"))
save_data("Sensitive info: password = 12345")
print(divide_numbers(10, 0))
import sqlite3
import os
import sys

# Hard-coded password (Security Issue)
ADMIN_PASSWORD = "12345"

def login(user_input):
    # Insecure authentication (Logic + Security Issue)
    if user_input == ADMIN_PASSWORD:
        print("Logged in as admin!")
    else:
        print("Access denied!")

# Database connection with no error handling (Quality Issue)
conn = sqlite3.connect("users.db")
cursor = conn.cursor()

# SQL injection vulnerability (Major Security Issue)
def get_user(username):
    query = "SELECT * FROM users WHERE name = '" + username + "';"
    cursor.execute(query)
    return cursor.fetchall()

# Insecure file writing (Security + Quality Issues)
def save_data(data):
    f = open("data.txt", "w")  # No context manager, overwrites file
    f.write(data)              # No validation or sanitization
    # file not closed properly (Resource leak)

# Crash-prone function with no input validation
def divide_numbers(a, b):
    return a / b

# Unreachable code + bad style
def do_something():
    return
    print("This will never run")

# Calling functions with unsafe values
login("wrongpassword")
print(get_user("'; DROP TABLE users;--"))
save_data("Sensitive info: password = 12345")
print(divide_numbers(10, 0))
import sqlite3
import os
import sys

# Hard-coded password (Security Issue)
ADMIN_PASSWORD = "12345"

def login(user_input):
    # Insecure authentication (Logic + Security Issue)
    if user_input == ADMIN_PASSWORD:
        print("Logged in as admin!")
    else:
        print("Access denied!")

# Database connection with no error handling (Quality Issue)
conn = sqlite3.connect("users.db")
cursor = conn.cursor()

# SQL injection vulnerability (Major Security Issue)
def get_user(username):
    query = "SELECT * FROM users WHERE name = '" + username + "';"
    cursor.execute(query)
    return cursor.fetchall()

# Insecure file writing (Security + Quality Issues)
def save_data(data):
    f = open("data.txt", "w")  # No context manager, overwrites file
    f.write(data)              # No validation or sanitization
    # file not closed properly (Resource leak)

# Crash-prone function with no input validation
def divide_numbers(a, b):
    return a / b

# Unreachable code + bad style
def do_something():
    return
    print("This will never run")

# Calling functions with unsafe values
login("wrongpassword")
print(get_user("'; DROP TABLE users;--"))
save_data("Sensitive info: password = 12345")
print(divide_numbers(10, 0))
import sqlite3
import os
import sys

# Hard-coded password (Security Issue)
ADMIN_PASSWORD = "12345"

def login(user_input):
    # Insecure authentication (Logic + Security Issue)
    if user_input == ADMIN_PASSWORD:
        print("Logged in as admin!")
    else:
        print("Access denied!")

# Database connection with no error handling (Quality Issue)
conn = sqlite3.connect("users.db")
cursor = conn.cursor()

# SQL injection vulnerability (Major Security Issue)
def get_user(username):
    query = "SELECT * FROM users WHERE name = '" + username + "';"
    cursor.execute(query)
    return cursor.fetchall()

# Insecure file writing (Security + Quality Issues)
def save_data(data):
    f = open("data.txt", "w")  # No context manager, overwrites file
    f.write(data)              # No validation or sanitization
    # file not closed properly (Resource leak)

# Crash-prone function with no input validation
def divide_numbers(a, b):
    return a / b

# Unreachable code + bad style
def do_something():
    return
    print("This will never run")

# Calling functions with unsafe values
login("wrongpassword")
print(get_user("'; DROP TABLE users;--"))
save_data("Sensitive info: password = 12345")
print(divide_numbers(10, 0))
import sqlite3
import os
import sys

# Hard-coded password (Security Issue)
ADMIN_PASSWORD = "12345"

def login(user_input):
    # Insecure authentication (Logic + Security Issue)
    if user_input == ADMIN_PASSWORD:
        print("Logged in as admin!")
    else:
        print("Access denied!")

# Database connection with no error handling (Quality Issue)
conn = sqlite3.connect("users.db")
cursor = conn.cursor()

# SQL injection vulnerability (Major Security Issue)
def get_user(username):
    query = "SELECT * FROM users WHERE name = '" + username + "';"
    cursor.execute(query)
    return cursor.fetchall()

# Insecure file writing (Security + Quality Issues)
def save_data(data):
    f = open("data.txt", "w")  # No context manager, overwrites file
    f.write(data)              # No validation or sanitization
    # file not closed properly (Resource leak)

# Crash-prone function with no input validation
def divide_numbers(a, b):
    return a / b

# Unreachable code + bad style
def do_something():
    return
    print("This will never run")

# Calling functions with unsafe values
login("wrongpassword")
print(get_user("'; DROP TABLE users;--"))
save_data("Sensitive info: password = 12345")
print(divide_numbers(10, 0))
import sqlite3
import os
import sys

# Hard-coded password (Security Issue)
ADMIN_PASSWORD = "12345"

def login(user_input):
    # Insecure authentication (Logic + Security Issue)
    if user_input == ADMIN_PASSWORD:
        print("Logged in as admin!")
    else:
        print("Access denied!")

# Database connection with no error handling (Quality Issue)
conn = sqlite3.connect("users.db")
cursor = conn.cursor()

# SQL injection vulnerability (Major Security Issue)
def get_user(username):
    query = "SELECT * FROM users WHERE name = '" + username + "';"
    cursor.execute(query)
    return cursor.fetchall()

# Insecure file writing (Security + Quality Issues)
def save_data(data):
    f = open("data.txt", "w")  # No context manager, overwrites file
    f.write(data)              # No validation or sanitization
    # file not closed properly (Resource leak)

# Crash-prone function with no input validation
def divide_numbers(a, b):
    return a / b

# Unreachable code + bad style
def do_something():
    return
    print("This will never run")

# Calling functions with unsafe values
login("wrongpassword")
print(get_user("'; DROP TABLE users;--"))
save_data("Sensitive info: password = 12345")
print(divide_numbers(10, 0))
import sqlite3
import os
import sys

# Hard-coded password (Security Issue)
ADMIN_PASSWORD = "12345"

def login(user_input):
    # Insecure authentication (Logic + Security Issue)
    if user_input == ADMIN_PASSWORD:
        print("Logged in as admin!")
    else:
        print("Access denied!")

# Database connection with no error handling (Quality Issue)
conn = sqlite3.connect("users.db")
cursor = conn.cursor()

# SQL injection vulnerability (Major Security Issue)
def get_user(username):
    query = "SELECT * FROM users WHERE name = '" + username + "';"
    cursor.execute(query)
    return cursor.fetchall()

# Insecure file writing (Security + Quality Issues)
def save_data(data):
    f = open("data.txt", "w")  # No context manager, overwrites file
    f.write(data)              # No validation or sanitization
    # file not closed properly (Resource leak)

# Crash-prone function with no input validation
def divide_numbers(a, b):
    return a / b

# Unreachable code + bad style
def do_something():
    return
    print("This will never run")

# Calling functions with unsafe values
login("wrongpassword")
print(get_user("'; DROP TABLE users;--"))
save_data("Sensitive info: password = 12345")
print(divide_numbers(10, 0))
import sqlite3
import os
import sys

# Hard-coded password (Security Issue)
ADMIN_PASSWORD = "12345"

def login(user_input):
    # Insecure authentication (Logic + Security Issue)
    if user_input == ADMIN_PASSWORD:
        print("Logged in as admin!")
    else:
        print("Access denied!")

# Database connection with no error handling (Quality Issue)
conn = sqlite3.connect("users.db")
cursor = conn.cursor()

# SQL injection vulnerability (Major Security Issue)
def get_user(username):
    query = "SELECT * FROM users WHERE name = '" + username + "';"
    cursor.execute(query)
    return cursor.fetchall()

# Insecure file writing (Security + Quality Issues)
def save_data(data):
    f = open("data.txt", "w")  # No context manager, overwrites file
    f.write(data)              # No validation or sanitization
    # file not closed properly (Resource leak)

# Crash-prone function with no input validation
def divide_numbers(a, b):
    return a / b

# Unreachable code + bad style
def do_something():
    return
    print("This will never run")

# Calling functions with unsafe values
login("wrongpassword")
print(get_user("'; DROP TABLE users;--"))
save_data("Sensitive info: password = 12345")
print(divide_numbers(10, 0))
import sqlite3
import os
import sys

# Hard-coded password (Security Issue)
ADMIN_PASSWORD = "12345"

def login(user_input):
    # Insecure authentication (Logic + Security Issue)
    if user_input == ADMIN_PASSWORD:
        print("Logged in as admin!")
    else:
        print("Access denied!")

# Database connection with no error handling (Quality Issue)
conn = sqlite3.connect("users.db")
cursor = conn.cursor()

# SQL injection vulnerability (Major Security Issue)
def get_user(username):
    query = "SELECT * FROM users WHERE name = '" + username + "';"
    cursor.execute(query)
    return cursor.fetchall()

# Insecure file writing (Security + Quality Issues)
def save_data(data):
    f = open("data.txt", "w")  # No context manager, overwrites file
    f.write(data)              # No validation or sanitization
    # file not closed properly (Resource leak)

# Crash-prone function with no input validation
def divide_numbers(a, b):
    return a / b

# Unreachable code + bad style
def do_something():
    return
    print("This will never run")

# Calling functions with unsafe values
login("wrongpassword")
print(get_user("'; DROP TABLE users;--"))
save_data("Sensitive info: password = 12345")
print(divide_numbers(10, 0))
import sqlite3
import os
import sys

# Hard-coded password (Security Issue)
ADMIN_PASSWORD = "12345"

def login(user_input):
    # Insecure authentication (Logic + Security Issue)
    if user_input == ADMIN_PASSWORD:
        print("Logged in as admin!")
    else:
        print("Access denied!")

# Database connection with no error handling (Quality Issue)
conn = sqlite3.connect("users.db")
cursor = conn.cursor()

# SQL injection vulnerability (Major Security Issue)
def get_user(username):
    query = "SELECT * FROM users WHERE name = '" + username + "';"
    cursor.execute(query)
    return cursor.fetchall()

# Insecure file writing (Security + Quality Issues)
def save_data(data):
    f = open("data.txt", "w")  # No context manager, overwrites file
    f.write(data)              # No validation or sanitization
    # file not closed properly (Resource leak)

# Crash-prone function with no input validation
def divide_numbers(a, b):
    return a / b

# Unreachable code + bad style
def do_something():
    return
    print("This will never run")

# Calling functions with unsafe values
login("wrongpassword")
print(get_user("'; DROP TABLE users;--"))
save_data("Sensitive info: password = 12345")
print(divide_numbers(10, 0))
import sqlite3
import os
import sys

# Hard-coded password (Security Issue)
ADMIN_PASSWORD = "12345"

def login(user_input):
    # Insecure authentication (Logic + Security Issue)
    if user_input == ADMIN_PASSWORD:
        print("Logged in as admin!")
    else:
        print("Access denied!")

# Database connection with no error handling (Quality Issue)
conn = sqlite3.connect("users.db")
cursor = conn.cursor()

# SQL injection vulnerability (Major Security Issue)
def get_user(username):
    query = "SELECT * FROM users WHERE name = '" + username + "';"
    cursor.execute(query)
    return cursor.fetchall()

# Insecure file writing (Security + Quality Issues)
def save_data(data):
    f = open("data.txt", "w")  # No context manager, overwrites file
    f.write(data)              # No validation or sanitization
    # file not closed properly (Resource leak)

# Crash-prone function with no input validation
def divide_numbers(a, b):
    return a / b

# Unreachable code + bad style
def do_something():
    return
    print("This will never run")

# Calling functions with unsafe values
login("wrongpassword")
print(get_user("'; DROP TABLE users;--"))
save_data("Sensitive info: password = 12345")
print(divide_numbers(10, 0))
import sqlite3
import os
import sys

# Hard-coded password (Security Issue)
ADMIN_PASSWORD = "12345"

def login(user_input):
    # Insecure authentication (Logic + Security Issue)
    if user_input == ADMIN_PASSWORD:
        print("Logged in as admin!")
    else:
        print("Access denied!")

# Database connection with no error handling (Quality Issue)
conn = sqlite3.connect("users.db")
cursor = conn.cursor()

# SQL injection vulnerability (Major Security Issue)
def get_user(username):
    query = "SELECT * FROM users WHERE name = '" + username + "';"
    cursor.execute(query)
    return cursor.fetchall()

# Insecure file writing (Security + Quality Issues)
def save_data(data):
    f = open("data.txt", "w")  # No context manager, overwrites file
    f.write(data)              # No validation or sanitization
    # file not closed properly (Resource leak)

# Crash-prone function with no input validation
def divide_numbers(a, b):
    return a / b

# Unreachable code + bad style
def do_something():
    return
    print("This will never run")

# Calling functions with unsafe values
login("wrongpassword")
print(get_user("'; DROP TABLE users;--"))
save_data("Sensitive info: password = 12345")
print(divide_numbers(10, 0))
import sqlite3
import os
import sys

# Hard-coded password (Security Issue)
ADMIN_PASSWORD = "12345"

def login(user_input):
    # Insecure authentication (Logic + Security Issue)
    if user_input == ADMIN_PASSWORD:
        print("Logged in as admin!")
    else:
        print("Access denied!")

# Database connection with no error handling (Quality Issue)
conn = sqlite3.connect("users.db")
cursor = conn.cursor()

# SQL injection vulnerability (Major Security Issue)
def get_user(username):
    query = "SELECT * FROM users WHERE name = '" + username + "';"
    cursor.execute(query)
    return cursor.fetchall()

# Insecure file writing (Security + Quality Issues)
def save_data(data):
    f = open("data.txt", "w")  # No context manager, overwrites file
    f.write(data)              # No validation or sanitization
    # file not closed properly (Resource leak)

# Crash-prone function with no input validation
def divide_numbers(a, b):
    return a / b

# Unreachable code + bad style
def do_something():
    return
    print("This will never run")

# Calling functions with unsafe values
login("wrongpassword")
print(get_user("'; DROP TABLE users;--"))
save_data("Sensitive info: password = 12345")
print(divide_numbers(10, 0))
import sqlite3
import os
import sys

# Hard-coded password (Security Issue)
ADMIN_PASSWORD = "12345"

def login(user_input):
    # Insecure authentication (Logic + Security Issue)
    if user_input == ADMIN_PASSWORD:
        print("Logged in as admin!")
    else:
        print("Access denied!")

# Database connection with no error handling (Quality Issue)
conn = sqlite3.connect("users.db")
cursor = conn.cursor()

# SQL injection vulnerability (Major Security Issue)
def get_user(username):
    query = "SELECT * FROM users WHERE name = '" + username + "';"
    cursor.execute(query)
    return cursor.fetchall()

# Insecure file writing (Security + Quality Issues)
def save_data(data):
    f = open("data.txt", "w")  # No context manager, overwrites file
    f.write(data)              # No validation or sanitization
    # file not closed properly (Resource leak)

# Crash-prone function with no input validation
def divide_numbers(a, b):
    return a / b

# Unreachable code + bad style
def do_something():
    return
    print("This will never run")

# Calling functions with unsafe values
login("wrongpassword")
print(get_user("'; DROP TABLE users;--"))
save_data("Sensitive info: password = 12345")
print(divide_numbers(10, 0))
import sqlite3
import os
import sys

# Hard-coded password (Security Issue)
ADMIN_PASSWORD = "12345"

def login(user_input):
    # Insecure authentication (Logic + Security Issue)
    if user_input == ADMIN_PASSWORD:
        print("Logged in as admin!")
    else:
        print("Access denied!")

# Database connection with no error handling (Quality Issue)
conn = sqlite3.connect("users.db")
cursor = conn.cursor()

# SQL injection vulnerability (Major Security Issue)
def get_user(username):
    query = "SELECT * FROM users WHERE name = '" + username + "';"
    cursor.execute(query)
    return cursor.fetchall()

# Insecure file writing (Security + Quality Issues)
def save_data(data):
    f = open("data.txt", "w")  # No context manager, overwrites file
    f.write(data)              # No validation or sanitization
    # file not closed properly (Resource leak)

# Crash-prone function with no input validation
def divide_numbers(a, b):
    return a / b

# Unreachable code + bad style
def do_something():
    return
    print("This will never run")

# Calling functions with unsafe values
login("wrongpassword")
print(get_user("'; DROP TABLE users;--"))
save_data("Sensitive info: password = 12345")
print(divide_numbers(10, 0))
import sqlite3
import os
import sys

# Hard-coded password (Security Issue)
ADMIN_PASSWORD = "12345"

def login(user_input):
    # Insecure authentication (Logic + Security Issue)
    if user_input == ADMIN_PASSWORD:
        print("Logged in as admin!")
    else:
        print("Access denied!")

# Database connection with no error handling (Quality Issue)
conn = sqlite3.connect("users.db")
cursor = conn.cursor()

# SQL injection vulnerability (Major Security Issue)
def get_user(username):
    query = "SELECT * FROM users WHERE name = '" + username + "';"
    cursor.execute(query)
    return cursor.fetchall()

# Insecure file writing (Security + Quality Issues)
def save_data(data):
    f = open("data.txt", "w")  # No context manager, overwrites file
    f.write(data)              # No validation or sanitization
    # file not closed properly (Resource leak)

# Crash-prone function with no input validation
def divide_numbers(a, b):
    return a / b

# Unreachable code + bad style
def do_something():
    return
    print("This will never run")

# Calling functions with unsafe values
login("wrongpassword")
print(get_user("'; DROP TABLE users;--"))
save_data("Sensitive info: password = 12345")
print(divide_numbers(10, 0))
import sqlite3
import os
import sys

# Hard-coded password (Security Issue)
ADMIN_PASSWORD = "12345"

def login(user_input):
    # Insecure authentication (Logic + Security Issue)
    if user_input == ADMIN_PASSWORD:
        print("Logged in as admin!")
    else:
        print("Access denied!")

# Database connection with no error handling (Quality Issue)
conn = sqlite3.connect("users.db")
cursor = conn.cursor()

# SQL injection vulnerability (Major Security Issue)
def get_user(username):
    query = "SELECT * FROM users WHERE name = '" + username + "';"
    cursor.execute(query)
    return cursor.fetchall()

# Insecure file writing (Security + Quality Issues)
def save_data(data):
    f = open("data.txt", "w")  # No context manager, overwrites file
    f.write(data)              # No validation or sanitization
    # file not closed properly (Resource leak)

# Crash-prone function with no input validation
def divide_numbers(a, b):
    return a / b

# Unreachable code + bad style
def do_something():
    return
    print("This will never run")

# Calling functions with unsafe values
login("wrongpassword")
print(get_user("'; DROP TABLE users;--"))
save_data("Sensitive info: password = 12345")
print(divide_numbers(10, 0))
import sqlite3
import os
import sys

# Hard-coded password (Security Issue)
ADMIN_PASSWORD = "12345"

def login(user_input):
    # Insecure authentication (Logic + Security Issue)
    if user_input == ADMIN_PASSWORD:
        print("Logged in as admin!")
    else:
        print("Access denied!")

# Database connection with no error handling (Quality Issue)
conn = sqlite3.connect("users.db")
cursor = conn.cursor()

# SQL injection vulnerability (Major Security Issue)
def get_user(username):
    query = "SELECT * FROM users WHERE name = '" + username + "';"
    cursor.execute(query)
    return cursor.fetchall()

# Insecure file writing (Security + Quality Issues)
def save_data(data):
    f = open("data.txt", "w")  # No context manager, overwrites file
    f.write(data)              # No validation or sanitization
    # file not closed properly (Resource leak)

# Crash-prone function with no input validation
def divide_numbers(a, b):
    return a / b

# Unreachable code + bad style
def do_something():
    return
    print("This will never run")

# Calling functions with unsafe values
login("wrongpassword")
print(get_user("'; DROP TABLE users;--"))
save_data("Sensitive info: password = 12345")
print(divide_numbers(10, 0))
import sqlite3
import os
import sys

# Hard-coded password (Security Issue)
ADMIN_PASSWORD = "12345"

def login(user_input):
    # Insecure authentication (Logic + Security Issue)
    if user_input == ADMIN_PASSWORD:
        print("Logged in as admin!")
    else:
        print("Access denied!")

# Database connection with no error handling (Quality Issue)
conn = sqlite3.connect("users.db")
cursor = conn.cursor()

# SQL injection vulnerability (Major Security Issue)
def get_user(username):
    query = "SELECT * FROM users WHERE name = '" + username + "';"
    cursor.execute(query)
    return cursor.fetchall()

# Insecure file writing (Security + Quality Issues)
def save_data(data):
    f = open("data.txt", "w")  # No context manager, overwrites file
    f.write(data)              # No validation or sanitization
    # file not closed properly (Resource leak)

# Crash-prone function with no input validation
def divide_numbers(a, b):
    return a / b

# Unreachable code + bad style
def do_something():
    return
    print("This will never run")

# Calling functions with unsafe values
login("wrongpassword")
print(get_user("'; DROP TABLE users;--"))
save_data("Sensitive info: password = 12345")
print(divide_numbers(10, 0))
import sqlite3
import os
import sys

# Hard-coded password (Security Issue)
ADMIN_PASSWORD = "12345"

def login(user_input):
    # Insecure authentication (Logic + Security Issue)
    if user_input == ADMIN_PASSWORD:
        print("Logged in as admin!")
    else:
        print("Access denied!")

# Database connection with no error handling (Quality Issue)
conn = sqlite3.connect("users.db")
cursor = conn.cursor()

# SQL injection vulnerability (Major Security Issue)
def get_user(username):
    query = "SELECT * FROM users WHERE name = '" + username + "';"
    cursor.execute(query)
    return cursor.fetchall()

# Insecure file writing (Security + Quality Issues)
def save_data(data):
    f = open("data.txt", "w")  # No context manager, overwrites file
    f.write(data)              # No validation or sanitization
    # file not closed properly (Resource leak)

# Crash-prone function with no input validation
def divide_numbers(a, b):
    return a / b

# Unreachable code + bad style
def do_something():
    return
    print("This will never run")

# Calling functions with unsafe values
login("wrongpassword")
print(get_user("'; DROP TABLE users;--"))
save_data("Sensitive info: password = 12345")
print(divide_numbers(10, 0))
import sqlite3
import os
import sys

# Hard-coded password (Security Issue)
ADMIN_PASSWORD = "12345"

def login(user_input):
    # Insecure authentication (Logic + Security Issue)
    if user_input == ADMIN_PASSWORD:
        print("Logged in as admin!")
    else:
        print("Access denied!")

# Database connection with no error handling (Quality Issue)
conn = sqlite3.connect("users.db")
cursor = conn.cursor()

# SQL injection vulnerability (Major Security Issue)
def get_user(username):
    query = "SELECT * FROM users WHERE name = '" + username + "';"
    cursor.execute(query)
    return cursor.fetchall()

# Insecure file writing (Security + Quality Issues)
def save_data(data):
    f = open("data.txt", "w")  # No context manager, overwrites file
    f.write(data)              # No validation or sanitization
    # file not closed properly (Resource leak)

# Crash-prone function with no input validation
def divide_numbers(a, b):
    return a / b

# Unreachable code + bad style
def do_something():
    return
    print("This will never run")

# Calling functions with unsafe values
login("wrongpassword")
print(get_user("'; DROP TABLE users;--"))
save_data("Sensitive info: password = 12345")
print(divide_numbers(10, 0))
import sqlite3
import os
import sys

# Hard-coded password (Security Issue)
ADMIN_PASSWORD = "12345"

def login(user_input):
    # Insecure authentication (Logic + Security Issue)
    if user_input == ADMIN_PASSWORD:
        print("Logged in as admin!")
    else:
        print("Access denied!")

# Database connection with no error handling (Quality Issue)
conn = sqlite3.connect("users.db")
cursor = conn.cursor()

# SQL injection vulnerability (Major Security Issue)
def get_user(username):
    query = "SELECT * FROM users WHERE name = '" + username + "';"
    cursor.execute(query)
    return cursor.fetchall()

# Insecure file writing (Security + Quality Issues)
def save_data(data):
    f = open("data.txt", "w")  # No context manager, overwrites file
    f.write(data)              # No validation or sanitization
    # file not closed properly (Resource leak)

# Crash-prone function with no input validation
def divide_numbers(a, b):
    return a / b

# Unreachable code + bad style
def do_something():
    return
    print("This will never run")

# Calling functions with unsafe values
login("wrongpassword")
print(get_user("'; DROP TABLE users;--"))
save_data("Sensitive info: password = 12345")
print(divide_numbers(10, 0))
