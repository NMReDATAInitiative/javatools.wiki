The project contains a graphical viewer (which might be extended to become an editor). The main class is `de.unikoeln.chemie.nmr.ui.gui.NMReDATAeditor`. A jar file can be downloaded from [here](http://nmr-sdbtest.nmr.uni-koeln.de/nmredata-editor.jar (this will change to github once ready).

Requirements for running this are a Java Runtime Environment 8 or higher. From Java 11, you also need to install JavaFX ([see here](https://openjfx.io/openjfx-docs/#install-javafx)). From Java 8 to Java 10, JavaFX was included with Java and only a JRE is needed.

If you have Java installed, it should be possible to double click the nmredata-editor.jar file to run the editor. Alternatively, it can be run from the command line using the command `java -jar nmredata-editor.jar`.

If you have the project checked out from github and use maven, the goal exec:java executes the program. This takes care of dependencies including JavaFX.

The user interface should be self-explanatory. Files can be opened, which will display the file (or show an error if there is a problem with reading the file, see below). The file can be saved in NMReData or jcamp-dx format. It can also be saved in LSD format. Such files can be processed by the [LSD Software](http://eos.univ-reims.fr/LSD/index_ENG.html) by Jean-Marc Nuzillard. This avoids the need to manually create LSD input files.

Reading a file in the viewer also checks the format of the file. If the file has syntactical problems (as defined by the NMReDATA specification at the [NMReDATA wiki](https://nmredata.org/wiki/NMReDATA_tag_format)), this will be displayed. A limited set of semantic checks will also be done, e. g. if all labels used in the spectra are part of the assignment. There is no chemical check (see the nmrshiftdb2 [quick check](https://nmrshiftdb.nmr.uni-koeln.de/nmrshiftdb/js_pane/P-Quickcheck) for this). Alternatively, a check can also be run from the command line. The command for doing this is:

    java -cp nmredata-editor.jar de.unikoeln.chemie.nmr.ui.cl.CheckFormat example.nmredata.sdf

