# Lab3
```java
public class Bukvar {
    private String name;

    private int[] count = new int[26]; // 26 букв алфавита

    // 1. Создание объекта
    public Bukvar(String name) {
        this.name = name;
    }

    // 1. Формат 1 («aaaaa c kkk» (без
    //пробелов между буквами))
    public String format1() {
        String res = "";
        for (int i = 0; i < 26; i++) {
            if (count[i] > 0) {
                if (res.length() > 0){
                    res = res + " ";
                }
                for (int j = 0; j < count[i]; j++) {
                    res = res + (char) ('a' + i);
                }
            }
        }
        return res;
    }

    // 1. Формат 2( «a-5; c-1; k-3» (в формате количества))
    public String format2() {
        String res = "";
        for (int i = 0; i < 26; i++) {
            if (count[i] > 0) {
                if (res.length() > 0){
                    res = res + "; ";
                }
                res = res + (char) ('a' + i) + "-" + count[i];
            }
        }
        return res;
    }

    //Смена регистра на строчной
    public char lowercase(char c){
        if (c>='A' && c<='Z'){
            return (char) (c + ('a'-'A'));
        }
        return c;
    }

    public String lowercase(String s) {
        String res = "";
        for (int i = 0; i < s.length(); i++) {
            res = res + lowercase(s.charAt(i));
        }
        return res;
    }

    // 2. Добавление буквы
    public void add(char c) {
        c = lowercase(c);
        count[c - 'a']++;
    }

    // 3. Количество конкретной буквы
    public int getCount(char c) {
        return count[c - 'a'];
    }

    // 4. Общее количество букв
    public int total() {
        int s = 0;
        for (int i = 0; i < 26; i++) {
            s = s + count[i];
        }
        return s;
    }

    // 5. Сборка слова с удалением букв из массива
    public String makeWord(String word) {
        word = lowercase(word);
        String res = "";
        for (int i = 0; i < word.length(); i++) {
            char c = word.charAt(i);
            int ind = c - 'a';
            if (count[ind] > 0) {
                res = res + c;
                count[ind]--;
            }
        }
        return res;
    }

    // 6. Проверка, можно ли собрать слово (без изменения массива)
    public boolean canMake(String word) {
        word = lowercase(word);
        int[] cop = new int[26];
        for (int i = 0; i < 26; i++) {
            cop[i] = count[i];
        }

        for (int i = 0; i < word.length(); i++) {
            int ind = word.charAt(i) - 'a';
            if (cop[ind] == 0) {
                return false;
            }
            cop[ind]--;
        }
        return true;
    }

    // 7. Сборка слова без изменения массива
    public String makeWordCopy(String word) {
        word = lowercase(word);
        int[] cop = new int[26];
        for (int i = 0; i < 26; i++) {
            cop[i] = count[i];
        }

        String res = "";
        for (int i = 0; i < word.length(); i++) {
            char c = word.charAt(i);
            int ind = c - 'a';
            if (cop[ind] > 0) {
                res = res + c;
                cop[ind]--;
            }
        }
        return res;
    }

    // 8. Прочитать слово, если возможно (с удалением букв)
    public String readIfPossible(String word) {
        if (canMake(word)) {
            return makeWord(word);
        }
        return "нельзя прочитать слово";
    }

    // 9. Сколько раз можно собрать указанное слово
    public int times(String word) {
        word = lowercase(word);
        int min = 1000000;
        for (int i = 0; i < word.length(); i++) {
            char c = word.charAt(i);
            int need = 0;
            for (int j = 0; j < word.length(); j++) {
                if (word.charAt(j) == c) {
                    need++;
                }
            }
            int can = count[c - 'a'] / need;
            if (can < min) {
                min = can;
            }
        }
        return min;
    }
}

// Изменяют исходный массив: add, makeWord, readIfPossible(при успехе изменяет)
// Не изменяют исходный массив: getCount, total, canMake, makeWordCopy, times, format1, format2
```




