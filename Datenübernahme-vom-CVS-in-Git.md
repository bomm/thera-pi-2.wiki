Die Entwicklung von Thera-Pi benutzt derzeit ein CVS auf Sourceforge. Um die Daten in Git zu übernehmen, wird cvs2git verwendet. Dazu wird zuerst mittels `rsync` eine Kopie des CVS-Repositorys geholt. Das Skript erzeugt dabei eine Sicherheitskopie des vorherigen Standes.

**`thera-pi-rsync.sh`**

    #! /bin/sh
    cd
    rm -rf thera-pi-cvs-rsync.old
    mv thera-pi-cvs-rsync thera-pi-cvs-rsync.old
    cd thera-pi-cvs-rsync
    rsync -av rsync://thera-pi.cvs.sourceforge.net/cvsroot/thera-pi .

Aus der CVS-Kopie werden mittels cvs2git die Daten für einen Import in Git extrahiert. Da das CVS nur die Sourceforge-Benutzernamen enthält, werden diese mit dem Skript `thera-pi-rewrite-committer.awk` modifiziert. Vor dem Import in Git wird das Repository als Tar gesichert, für den Fall, daß Fehler auftreten.

**`thera-pi-cvs2git.sh`**

    #! /bin/sh
    cvs2git --blobfile=$HOME/git-blob.dat --dumpfile=$HOME/git-dump.dat --username=cvs2git --encoding=utf8 --encoding=latin1 --encoding=cp1252 ~/thera-pi-cvs-rsync/thera-pi || exit $?
    $HOME/thera-pi-rewrite-committer.awk $HOME/git-dump.dat >  $HOME/git-dump-new.dat || exit $?
    cd  || exit $?
    tar cvzf thera-pi-from-cvs.git.tar.gz thera-pi-from-cvs.git || exit $?
    cd thera-pi-from-cvs.git || exit $?
    cat $HOME/git-blob.dat $HOME/git-dump-new.dat | git fast-import || exit $?

Dieses Skript ersetzt die Sourceforge-Benutzernamen als Committer durch Realnamen (soweit bekannt) und Sourceforge-E-Mail-Adressen. Die Realnamen wurden den Profil-Informationen auf Sourceforge bzw. dem Thera-Pi-Forum entnommen. Die E-Mail-Adressen wurden schematisch gebildet und nicht auf Gültigkeit überprüft. (Es sind möglicherweise auch Benutzernamen enthalten, die nicht im Thera-Pi-CVS vorkommen.)

**`thera-pi-rewrite-committer.awk`**

    #! /usr/bin/awk -f
    {
      known=0;
      email="<" $2 ">";
      if(($1 == "committer") && ($3 == email)) {
        $3 = "<" $2 "@users.sourceforge.net>";
        switch($2) {
        case "bomm":
          $2 = "Bodo Meissner"; break;
        case "cbreuning":
          $2 = "Christian Breuning"; break;
        case "ernstlehmann":
          $2 = "Ernst Lehmann"; break;
        case "gross1":
          $2 = "Alexander Gross"; break;
        case "jannyp":
          $2 = "Jann-Henrik Pflueger"; break;
        case "obehmer":
          $2 = "Oliver Behmer"; break;
        case "pitpalme":
          $2 = "Pit Palme"; break;
        case "sonnenreich":
          $2 = "Ralf Kramer"; break;
        case "thera-pi":
        case "steinhilber":
          $2 = "Juergen Steinhilber"; break;
        case "witchcorp":
          $2 = "Bianca Orth"; break;
        case "root":
        case "uid339452":
          known=1;
        default:
          if(!known) print "WARNING: unknown user " $2 > "/dev/stderr"
          $3 = email; break;
        }
      }
      print;
    }

Nach diesem Ablauf befindet sich in `thera-pi-from-cvs.git` eine (leicht modifizierte) Kopie des CVS. Bisher gab es keine Konflikte bei der wiederholten Ausführung des Ablaufs. Dieses Git-Repository wird auf Github übertragen als `bomm/thera-pi`. Darin werden keine anderen Änderungen vorgenommen, weil im Fall von Fehlern beim Import-Ablauf möglicherweise das gesamte Repository verworfen und neu erstellt werden muß.

Das Repository `bomm/thera-pi-2` ist im Prinzip ein Fork von `bomm/thera-pi`. (Nur anders realisiert, weil man bei Github keinen Fork von einem eigenen Projekt erlaubt.) Der `master`-Zweig soll immer dem CVS entsprechen. Vom CVS unabhängige Änderungen werden nur in anderen Zweigen vorgenommen.