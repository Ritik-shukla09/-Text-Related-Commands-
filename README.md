
#  Linux Text Commands Cheatsheet*

### 1. cat – Concatenate and Display File Content

* `cat file.txt` → Display the content of a file.
* `cat file1 file2` → Show contents of multiple files one after another.
* `cat > file.txt` → Create a new file and write text (press `Ctrl + D` to save).
* `cat >> file.txt` → Append text to an existing file.
* `cat file1 file2 > newfile.txt` → Combine multiple files into a new one.
* `cat file1 >> file2` → Append file1’s content to file2.
* `cat -n file.txt` → Show line numbers for all lines.



### 2. less – Advanced File Viewer

* `less file.txt` → View a file one screen at a time (scroll up & down).
* `cat file.txt | less` → Pipe output into `less` for smooth scrolling.
* `less -N file.txt` → Show line numbers along with line.
* `g` → Jump to the beginning of the file.
* `G` → Jump to the end of the file.
* `q` → Quit `less` viewer.

* ## 3. more – View File Content Page by Page

* `more file.txt` → Open a file one page at a time.
* `more +10 file.txt` → Start displaying from line 10.
* `cat file.txt | more` → Pipe long output to view page by page.
* `spacebar` → Move forward one page.
* `ENTER` → Move forward one line.
* `b` → Move backward one page.

### 4. grep – Search for Text Patterns in Files

* `grep "word" file.txt` → Search for a specific word in a file.
* `grep "word" file1 file2` → Search in multiple files at once.
* `grep -i "word" file.txt` → Case-insensitive search.
* `grep -n "word" file.txt` → Show line numbers of matches along with line. 
* `grep -v "word" file.txt` → Show lines **not** containing the word.
---

### 5. tail – View the Last Lines of a File

* `tail file.txt` → Show the last 10 lines of a file.
* `tail -n 20 file.txt` → Show the last 20 lines.
* `tail -n +5 file.txt` → Show file starting from line 5.

---

### 6. sort – Sort Lines of Text Files

* `sort file.txt` → Sort lines alphabetically (A → Z).
* `sort -r file.txt` → Sort in reverse order (Z → A).
* `sort -u file.txt` → Remove duplicate lines.
* `sort file1 file2 > sorted.txt` → Combine and sort multiple files.

---

### 7. wc – Word, Line, and Character Count

* `wc file.txt` → Show lines, words, and characters in a file.
* `wc -l file.txt` → Count lines only.
* `wc -w file.txt` → Count words only.
* `wc -L file.txt` → Show the longest line length.
* `ls | wc -l` → Count number of files in a directory.

