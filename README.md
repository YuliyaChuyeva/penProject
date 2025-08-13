1. testGetActualColor Метод getColor() всегда возвращает BLUE
2. testWriteNull Метод write() не проверяет word на null, что вызывает NullPointerExceptiontestWriteWithSmallInkAndLargeSizeLetter. При недостатке чернил вызывается substring(0, inkContainerValue), что может привести к StringIndexOutOfBoundsException, если inkContainerValue больше длины слова.
3. testWriteWhenInkCountsSpace Метод write() учитываются пробелы, расходуюся чернилы на пробелы 
4. testWriteWithDifferentSizeLetter  Метод write() при sizeLetter=0 , не расходуются чернила
5. testWriteWithDifferentSizeLetter  Метод write() sizeLetter<0 , писать должно быть запрещено, так как при записи слова происходит увеличение чернил
6. testWriteWithDifferentSizeLetter  Метод write()  Когда Мало чернил и большой размер букв. Не хватает даже на один символ.Выбрасывает исключение StringIndexOutOfBoundsException
7. testWrite_FractionalSizeLetter метод write() Поле чернила имеет тип int, но в расчётах используется с double. При вычитании  объёма чернил происходит потеря дробной части, что приводит к потере точности и некорректному расходу чернил.Чернила расходуются быстрее, чем должны. Чернил в ручке показывается меньше, чем есть на самом деле
Конструктор позволяет отрицательные значения чернил и размер букв
