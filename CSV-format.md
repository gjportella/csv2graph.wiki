The CSV File Format

CSV is a text-based file format. It is composed by data separated by a delimiter character, with each line ending with a LF or CRLF character. In Java language, the ending line character is represented by the '\n' character.
 
Assuming the delimiter character has the value of ';', the CSV has the following format:

a) Line 0 (or the CSV first line):

<name of the graph>;<node 1 label>;<node 2 label>; ... ; <node n label>

b) Succeeding lines (line 1, 2 and others):
<node 1 label>;<empty or 1>; ... ;<empty or 1>

<node 2 label>;<empty or 1>; ... ;<empty or 1>

.

.

.

<node n label>;<empty or 1>; ... ;<empty or 1>

Where 1 indicates a transition from node ith to node jth (that is from line i and column j).
