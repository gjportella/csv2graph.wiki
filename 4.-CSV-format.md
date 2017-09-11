The CSV File Format

CSV is a text-based file format. It is composed by data separated by a delimiter character, with each line ending with a LF or CRLF character. In Java language, the ending line character is represented by the '\n' character.
 
Assuming the delimiter character has the value of ';', the CSV has the following format:

a) Line 1 (or the CSV first line):

    <graph_name>;<node_1_label>;<node_2_label>; ... ;<node_n_label>

b) Succeeding lines (line 2, 3 and others):

    <node_1_label>;<empty_or_1>; ... ;<empty_or_1>
    <node_2_label>;<empty_or_1>; ... ;<empty_or_1>
    ...
    <node_n_label>;<empty_or_1>; ... ;<empty_or_1>

Where 1 indicates a transition from node ith to node jth (that is from line i and column j).
