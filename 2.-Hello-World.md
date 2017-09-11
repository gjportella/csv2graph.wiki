This step-by-step example will guide you to parse a simple CSV file to a graph.

Step 1: create you CSV file.

In this step, create a simple CSV file with a graph containing 3 nodes. Copy the text below into a text file and save it as “sample.csv”.

    sample;1;2;3
    1;;1;
    2;1;;1
    3;1;;1

Step 2: convert the CSV to DOT language.

Run the csv2graph.jar. Select the sample.csv using the file picker like shown in the picture below. Click on the “Processar” button and seer the results in the Console and Graphviz text areas.

Step 3: plot the graph using Graphviz.

Copy the resulting text in DOT language from the Graphviz text area and paste into a new project in Graphviz tool. After that, you can generate a picture using the “Run” button. You can even export the generated image to a file, using one of the predefined layout algorithms. (See some examples at the Example section of this Wiki.)
