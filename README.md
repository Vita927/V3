### Лабораторная работа3

### Tutorial
### 1.Устанавливаем имя пользователя GitHub

```bash
export GITHUB_USERNAME=Vita927
```
### 2.Переходим в рабочую директорию
```
cd ${GITHUB_USERNAME}/workspace
pushd .
source scripts/activate
```
### 3.Клонируем lab02 как основу для lab03 и настраиваем remote
```
git clone https://github.com/${GITHUB_USERNAME}/lab02.git projects/lab03
cd projects/lab03
git remote remove origin
git remote add origin https://github.com/${GITHUB_USERNAME}/lab03.git
```
Результат: Создана локальная папку lab03, скопированы файлы из lab02, изменен remote
### 4.Собираем статическую библиотеку вручную
```
g++ -std=c++11 -I./include -c sources/print.cpp
ls print.o
nm print.o | grep print
ar rvs print.a print.o
file print.a
```
### 5.Собираем example1
```
g++ -std=c++11 -I./include -c examples/example1.cpp
ls example1.o
g++ example1.o print.a -o example1
./example1 && echo
```
Результат: программа выводит hello
### 6.Собираем example2
```
g++ -std=c++11 -I./include -c examples/example2.cpp
nm example2.o
g++ example2.o print.a -o example2
./example2
cat log.txt && echo
```
Результат: текст записан в другой файл, программа снова выводит hello
### 7.Очищаем ручную сборку
```
rm -rf example1.o example2.o print.o print.a example1 example2 log.txt
```
Результат: все временные файлы удалены
### 8. Создаем CMakeLists.txt 
```
cat > CMakeLists.txt <<EOF
cmake_minimum_required(VERSION 3.4)
project(print)
EOF

cat >> CMakeLists.txt <<EOF
set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
EOF

cat >> CMakeLists.txt <<EOF
add_library(print STATIC \${CMAKE_CURRENT_SOURCE_DIR}/sources/print.cpp)
EOF

cat >> CMakeLists.txt <<EOF
include_directories(\${CMAKE_CURRENT_SOURCE_DIR}/include)
EOF
```
Результат: Создан файл CMakeLists.txt с первыми строками
### 9. Собираем через CMake
```
cmake -H. -B_build
cmake --build _build
```
### 10. Добавляем примеры в CMakeLists.txt
```
cat >> CMakeLists.txt <<EOF

add_executable(example1 \${CMAKE_CURRENT_SOURCE_DIR}/examples/example1.cpp)
add_executable(example2 \${CMAKE_CURRENT_SOURCE_DIR}/examples/example2.cpp)
EOF

cat >> CMakeLists.txt <<EOF

target_link_libraries(example1 print)
target_link_libraries(example2 print)
EOF
```
Результат: добавлена связь примеров с библиотекой 
### 11. Пересобираем
```
cmake --build _build
cmake --build _build --target print
cmake --build _build --target example1
cmake --build _build --target example2
```
### 12. Проверяем результат
```
ls -la _build/libprint.a
_build/example1 && echo hello
_build/example2
cat log.txt && echo hello
rm -rf log.txt
```
### 13. Создаем финальный CMakeLists.txt
```
cat > CMakeLists.txt <<'EOF'
cmake_minimum_required(VERSION 3.4)
project(print)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_library(print STATIC ${CMAKE_CURRENT_SOURCE_DIR}/sources/print.cpp)

include_directories(${CMAKE_CURRENT_SOURCE_DIR}/include)

add_executable(example1 ${CMAKE_CURRENT_SOURCE_DIR}/examples/example1.cpp)
add_executable(example2 ${CMAKE_CURRENT_SOURCE_DIR}/examples/example2.cpp)

target_link_libraries(example1 print)
target_link_libraries(example2 print)

install(TARGETS print
    ARCHIVE DESTINATION lib
    LIBRARY DESTINATION lib
    RUNTIME DESTINATION bin
)

install(FILES ${CMAKE_CURRENT_SOURCE_DIR}/include/print.hpp
    DESTINATION include
)
EOF
```
### 14. Устанавливаем проект в папку _install
```
cmake -H. -B_build -DCMAKE_INSTALL_PREFIX=_install
cmake --build _build --target install
tree _install
```
### 15. Создаем репозиторий и меняем название на lab03
```
cd ~/Vita927/workspace/projects/Lab03
git remote remove origin
git remote add origin https://github.com/Vita927/lab03.git
git push -u origin master
```
Результат: репозиторий lab03 создан и заполнен
### Homework
### Задание 1

```
cd ~/Vita927/workspace
mkdir -p homework/formatter_lib
cd homework/formatter_lib
cat > formatter.h <<'EOF'
#ifndef FORMATTER_H
#define FORMATTER_H
#include <string>
std::string format(const std::string& message);
#endif
EOF
cat > formatter.cpp <<'EOF'
#include "formatter.h"
std::string format(const std::string& message) {
    return "Formatted: " + message;
}
EOF
cat > CMakeLists.txt <<'EOF'
cmake_minimum_required(VERSION 3.4)
project(formatter)
set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
add_library(formatter STATIC ${CMAKE_CURRENT_SOURCE_DIR}/formatter.cpp)
target_include_directories(formatter PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
EOF
```
Результат: создана структура папок и файлы

```
mkdir -p build && cd build
cmake ..
cmake --build .
```
Результат: собрали все
### Задание 2
```
cd ~/Vita927/workspace/homework
mkdir -p formatter_ex_lib
cd formatter_ex_lib
```
Результат: создана папка formatter_ex_lib

```
cat > formatter_ex.h <<'EOF'
std::string format_ex(const std::string& message);
EOF
```
Результат: создан файл formatter_ex.h

```
cat > formatter_ex.cpp <<'EOF'
std::string format_ex(const std::string& message) {
    return format("[ERROR] " + message);
}
EOF
```
Результат: создан файл formatter_ex.cpp

```
cat > CMakeLists.txt <<'EOF'
cmake_minimum_required(VERSION 3.4)
project(formatter_ex)
set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(FORMATTER_LIB_PATH ${CMAKE_CURRENT_SOURCE_DIR}/../formatter_lib)
add_library(formatter_ex STATIC ${CMAKE_CURRENT_SOURCE_DIR}/formatter_ex.cpp)
target_include_directories(formatter_ex PUBLIC 
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${FORMATTER_LIB_PATH}
)
add_subdirectory(${FORMATTER_LIB_PATH} ${CMAKE_BINARY_DIR}/formatter_lib)
target_link_libraries(formatter_ex formatter)
EOF
```
Результат: создан CMakeLists.txt, настроена сборка статической библиотеки

```
mkdir -p build && cd build
cmake ..
cmake --build .
```
Результат: собрана библиотека
### Задание 3.1
### Переходим в папку homework и создаем новую
```
cd ~/Vita927/workspace/homework
mkdir -p hello_world
cd hello_world
```
### Создаем исходный файл программы, которая выводит отформатированное сообщение
```
cat > hello_world.cpp <<'EOF'
int main() {
    std::cout << format_ex("Hello, World!") << std::endl;
    return 0;
}
EOF
```
### Создаем файл сборки

```
cat > CMakeLists.txt <<'EOF'
cmake_minimum_required(VERSION 3.4)
project(hello_world)
set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(FORMATTER_EX_PATH ${CMAKE_CURRENT_SOURCE_DIR}/../formatter_ex_lib)
add_executable(hello_world ${CMAKE_CURRENT_SOURCE_DIR}/hello_world.cpp)
add_subdirectory(${FORMATTER_EX_PATH} ${CMAKE_BINARY_DIR}/formatter_ex_lib)
target_link_libraries(hello_world formatter_ex)
EOF
```
### Создаем папку для сборки

```
mkdir -p build && cd build
cmake ..
cmake --build .
```
### Задание 3.2
### Возвращаемся в папку homework и создаем папку для библиотеки solver
```
cd ~/Vita927/workspace/homework
mkdir -p solver_lib
cd solver_lib
```
### Создаем заголовочный файл с объявлением функции
 
```
cat > solver.h <<'EOF'
std::pair<double, double> solve(double a, double b, double c);
EOF
```
### Создаем файл с реалезацией функции

```
cat > solver.cpp <<'EOF'
std::pair<double, double> solve(double a, double b, double c) {
    double d = b * b - 4 * a * c;
    double x1 = (-b + sqrt(d)) / (2 * a);
    double x2 = (-b - sqrt(d)) / (2 * a);
    return {x1, x2};
}
EOF
```
### Создаем файл сборки

```
cat > CMakeLists.txt <<'EOF'
cmake_minimum_required(VERSION 3.4)
project(solver_lib)
set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
add_library(solver_lib STATIC ${CMAKE_CURRENT_SOURCE_DIR}/solver.cpp)
target_include_directories(solver_lib PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
EOF
```
### Создаем папку сборки

```
mkdir -p build && cd build
cmake ..
cmake --build .
```
### Задание 3.3
### Переходим в папку homework и создаем новую папку для приложения
```
cd ~/Vita927/workspace/homework
mkdir -p solver
cd solver
```
### Создаем программу, которая решает уравнение
```
cat > solver.cpp <<'EOF'
int main() {
    double a = 1, b = -3, c = 2;
    auto roots = solve(a, b, c);
    std::string result = "Roots: " + std::to_string(roots.first) + ", " + std::to_string(roots.second);
    std::cout << format_ex(result) << std::endl;
    return 0;
}
EOF
```
### Создаем файл сборки, подключающий formatter_ex. solver_lib
```
cat > CMakeLists.txt <<'EOF'
cmake_minimum_required(VERSION 3.4)
project(solver)
set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(FORMATTER_EX_PATH ${CMAKE_CURRENT_SOURCE_DIR}/../formatter_ex_lib)
set(SOLVER_LIB_PATH ${CMAKE_CURRENT_SOURCE_DIR}/../solver_lib)
add_executable(solver ${CMAKE_CURRENT_SOURCE_DIR}/solver.cpp)
add_subdirectory(${FORMATTER_EX_PATH} ${CMAKE_BINARY_DIR}/formatter_ex_lib)
add_subdirectory(${SOLVER_LIB_PATH} ${CMAKE_BINARY_DIR}/solver_lib)
target_link_libraries(solver formatter_ex solver_lib)
EOF
```
### Создаем папку для сборки
```
mkdir -p build && cd build
cmake ..
cmake --build .
```