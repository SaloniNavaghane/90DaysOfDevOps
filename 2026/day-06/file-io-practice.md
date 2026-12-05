# Day 6

**use of > >>**

touch notes.txt

echo "Line 1" > notes.txt

echo "Line2" >> notes.txt

**Use of tee: to display and write at same time**

echo "Line 3" | tee -a notes.txt

**Use of cat : display content**

cat notes.txt

**use of head and tail**

head: head -n 5 notes.txt
tail: tail -n 4 notes.txt

here -n is number of lines if we do not mention the same system will take 10 number by default


![alt text]({512137A1-E853-4281-9BF1-2A9797ECE9F8}.png)
![alt text]({CF5F8397-C40A-451B-9FEB-33B4AC88C640}.png)
![alt text]({13271475-AE08-4446-985A-613E94354A14}.png)