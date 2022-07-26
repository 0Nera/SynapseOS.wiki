# Работа с stdio.c

**_ПРОШУ ОБРАТИТЬ ВНИМАНИЕ! НА МОМЕНТ НАПИСАНИЯ ДОКУМЕНТАЦИИ ФУНКЦИОНАЛ STDIO НЕДОРАБОТАН!_**

***

### Простой пример с обрабткой ошибок:
```C

    // Указываем путь к файлу
    
    char * pathfile = "/initrd/readme.txt";

    // Открываем файл (режим работы пока не важно, так как особо не проверяется)

    FILE* filetest = fopen(pathfile,"r");

    // Получаем код ошибки и выводим её

    if (ferror(filetest) != 0){

        (perror(filetest,"Error"));

        // Покажим откладочную информацию

        fdebuginfo(filetest);

    } else {
        // Получаем размер файла

        uint32_t fSize = fsize(filetest);

        // Получаем содержимое файла

        char * buffer = fread(filetest);

        // Закончили работу с файлом

        fclose(filetest);

        // Выводим текст

        tty_printf("Debug stdio.c:\n\tPath: %s\n\tSize: %d\n\tText: %s\n",pathfile,fSize,buffer);

    }
```

***
### uint32_t ferror(FILE* stream)

Для получения кода ошибка
***
### void perror(FILE* stream,char* s)

Вывести ошибку при обработки потока данных с пользовательским сообщением
***
### FILE* fopen(const char* filename, const char* mode)

Открыть файл для работы с ним
***
### void fclose(FILE* stream)

Закрыть файл после работы с ним
***
### int32_t fsize(FILE* stream)

Получить размер файла в байтах
***
### char* fread(FILE* stream)

Получить содержимое файла
***
### int64_t ftell(FILE* stream)

Получить позицию в файле
***
### int64_t fseek(FILE* stream, int64_t offset, uint32_t whence)

Установка позиции в потоке данных относительно текущей позиции
***
### void fsetpos(FILE* stream, int64_t pos)

Установка позиции в потоке данных
***
### void rewind(FILE* stream)

Установка текущей позиции для чтения/записи в начало файла.
***
### int64_t fgetpos(FILE* stream)

Получить позицию в файле
***
### void fdebuginfo(FILE* stream)

Вывести откладочную информацию о файле