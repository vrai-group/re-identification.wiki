QT Creator offre due differenti modalità di compilazione del codice, chiamate rispettivamente "Debug" e "Release": la prima contiene informazioni aggiuntive utili al debugging ed è quindi utilizzata in fase di collaudo del software, la seconda, al contrario, produce la versione finale dell'eseguibile, pronta per essere rilasciata.
Volendo avvalersi di librerie esterne (nel caso in esame le OpenCV) è necessario inserire nel file <nome_progetto.pro> delle opportune direttive.
Innanzitutto occorre specificare, attraverso INCLUDEPATH +=<percorso_file_h> la directory dove reperire i file di intestazione; nel caso di specie si avrà:

INCLUDEPATH += C:/OpenCV2411/opencv/build/include

A questo punto occorre inserire, preceduti da "-l", i nomi delle librerie da linkare e, in un'altra riga, preceduto da "-L", il percorso assoluto dove esse si trovano, il tutto distinguendo tra la modalità di compilazione c.d. "Debug" e quella "Release":

CONFIG(debug,debug|release)

{

   LIBS += -lopencv_core2411 -lopencv_highgui2411 -lopencv_imgproc2411

   LIBS += -L\OpenCV2411\opencv\build\Mingw\lib

}

CONFIG(release,debug|release)

{

   LIBS += -lopencv_core2411 -lopencv_highgui2411

   LIBS += -L\OpenCV2411\opencv\build\Mingw\bin

}

In ogni progetto, per qualsiasi delle due modalità di compilazione scelte, è necessario configurare opportunamente l'ambiente di esecuzione: cliccare su Projects sulla sinistra, poi su "Run" e, in fondo, nella sezione "Run Environment" aggiungere alla stringa che rappresenta il valore della variabile PATH, facendolo precedere da ";", il valore:

C:\OpenCV2411\opencv\build\Mingw\bin
