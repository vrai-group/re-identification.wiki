In questa wiki vengono descritte le fasi del processo di installazione degli strumenti software necessari all'elaborazione di immagini digitali, tenuto conto della necessità di avere, all'interno del gruppo di lavoro, un ambiente di sviluppo condiviso e che garantisca la portabilità su piattaforme eterogenee delle librerie e del codice sviluppato.
Il linguaggio di programmazione che verrà poi usato sarà il C++.

Di seguito le fasi:

1. download dal sito https://www.qt.io/download/ ed installazione dell'I.D.E. QtCreator per Windows, con integrazione del modulo di compilazione Mingw 4.8.

2. download dal sito http://www.cmake.org/download/ di CMake 3.x.x, strumento per la generazione del Makefile, passo propedeutico alla compilazione.Nella fase di installazione è consigliabile selezionare l'opzione per cui il programma aggiungerà il suo percorso nella variabile d'ambiente PATH di sistema (quindi relativa a tutti gli utenti).

3. riprendere tramite il Pannello di controllo la maschera di configurazione delle variabili d'ambiente ed inserire all'interno di PATH  anche il percorso del Tool di compilazione Mingw (nel caso in esame C:\Qt\Qt5.x.x\Tools\mingw48_32\bin).

4. download dal sito http://sourceforge.net/projects/opencvlibrary/files/ delle librerie OpenCV 2.4.11 per Windows: si tratta di un eseguibile che si "autoscompatta" in una diretory indicata dall'utente, nel caso di specie C:\OpenCV2411\.

5. eseguire CMake: 

    1.  nel campo in corrispondenza di "Where is the source code" inserire il percorso assoluto della  
   cartella contenente i file sorgenti (nel caso in esame C:/OpenCV2411/opencv/sources/);

    2.  nel campo in corrispondenza di "Where to build the binaries" inserire il percorso assoluto della
   cartella dove si vogliono porre i file compilati (nel caso in esame C:/OpenCV2411/opencv/build/Mingw);
   
    3. cliccare su "Configure": 

        1. il sistema comunicherà innanzitutto che la directory dove si vogliono riversare i file binari 
       non esiste e si offrirà di crearla: cliccare su Si; 
     
        2. a questo punto nella finestra che si aprirà selezionare nella tendina la voce "MinGW MakeFiles" e spuntare "Specify native compilers": nella finestra che si aprirà inserire i percorsi dei compilatori C++ e C (nel caso di specie:

            * C:/Qt/Qt5.x.x/Tools/mingw48_32/bin/g++.exe (C++)
            * C:/Qt/Qt5.x.x/Tools/mingw48_32/bin/gcc.exe  (C)

        3.  cliccare su Finish per avviare la generazione automatica del Makefile;
   
    4. apparirà una lista di flag che possono essere (de)spuntati; per maggiore compatibilità con l'I.D.E. sopra indicato spuntare "WITH_QT";
   
    5. cliccare su "Generate" per generare la nuova versione, questa volta "personalizzata", del Makefile


6. dal prompt di MS-DOS recarsi sulla directory indicata al passo 5.2 come destinazione dei file compilati
   (C:/OpenCV2411/opencv/build/Mingw) ed avviare il tool di compilazione mingw32-make.
   E' possibile, come nel caso in esame, velocizzare il processo sfruttando l'architettura multicore del 
   sistema attraverso l'opzione -j <numero_core+1> per cui, per un sistema quad-core, si avrebbe:
   mingw32-make -j 5. 