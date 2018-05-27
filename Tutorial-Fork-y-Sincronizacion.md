Hacer Fork desde la pagina de Github. Esto nos crea una copia del poyecto en nuestra cuenta de usuario de Github.
Para crear una copia local en nuestra pc clonamos el Fork creado, para esto seguir estos pasos:

    moto@-:~/GitRepos/$ git clone https://github.com/nanomoretti/reconocedordebilletes
    moto@-:~/GitRepos/$ cd reconocedordebilletes 

Ver los repositorios remotos agregados en nuestra copia de trabajo
    
    moto@-:~/GitRepos/reconocedordebilletes$ git remote -v
    origin	https://github.com/nanomoretti/reconocedordebilletes.git (fetch)
    origin	https://github.com/nanomoretti/reconocedordebilletes.git (push)

Agregar el repositorio original de Javier
    
    moto@-:~/GitRepos/reconocedordebilletes$ git remote add upstream https://github.com/javierbrk/reconocedordebilletes.git

Confirmar que se agrego 
    
    moto@-:~/GitRepos/reconocedordebilletes$ git remote -v
    origin	https://github.com/nanomoretti/reconocedordebilletes.git (fetch)
    origin	https://github.com/nanomoretti/reconocedordebilletes.git (push)
    upstream	https://github.com/javierbrk/reconocedordebilletes.git (fetch)
    upstream	https://github.com/javierbrk/reconocedordebilletes.git (push)

Traer los ultimos cambios del repo original
    
    moto@-:~/GitRepos/reconocedordebilletes$ git fetch upstream 

    remote: Counting objects: 27, done.

    remote: Compressing objects: 100% (15/15), done.

    remote: Total 27 (delta 9), reused 25 (delta 7), pack-reused 0

    Unpacking objects: 100% (27/27), done.

    De https://github.com/javierbrk/reconocedordebilletes
 
    * [new branch]      gh-pages   -> upstream/gh-pages
 
    * [new branch]      master     -> upstream/master


Posicionarse en el master local
    
    moto@-:~/GitRepos/reconocedordebilletes$ git checkout master 

    Ya está en «master»

    Your branch is up-to-date with 'origin/master'.

Hacer merge del master local con el repo que agregamos 
    
    moto@-:~/GitRepos/reconocedordebilletes$ git merge upstream/master 

    Updating 21863e9..58a3e5b

    Fast-forward
 
    README.md                                          |  55 ++--
 
    Recon-J/src/inti/recon/ReconActivity.java          | 314 +-------------------
 
    Recon-J/src/inti/recon/backend/BillSearch.java     |   9 +
 
    Recon-J/src/inti/recon/{ => backend}/Billete.java  |   2 +-
 
    .../src/inti/recon/backend/SimpleBillSearch.java   | 329 +++++++++++++++++++++
 
    ReconTest/.gitignore                               |  39 +++
 
    .../src/inti/recon/test/ReconocerValidacion.java   | 276 ++++++++---------
 
    7 files changed, 551 insertions(+), 473 deletions(-)
 
    create mode 100644 Recon-J/src/inti/recon/backend/BillSearch.java
 
    rename Recon-J/src/inti/recon/{ => backend}/Billete.java (97%)
 
    create mode 100644 Recon-J/src/inti/recon/backend/SimpleBillSearch.java
 
    create mode 100644 ReconTest/.gitignore

Ver el status de nuestro repo
    
    moto@-:~/GitRepos/reconocedordebilletes$ git status 

    En la rama master

    Su rama está delante de «origin/master« para 5 commits.
  
    (use "git push" to publish your local commits)


    nothing to commit, working directory clean
 
Ahora modificamos un archivo y realizamos un add y commit para agregarlo a la copia local
    
    moto@-:~/GitRepos/reconocedordebilletes$ git add README.md 
    moto@-:~/GitRepos/reconocedordebilletes$ git commit -m "modificacion de prueba"

Subimos los cambios al repo personal de Github
    
    moto@-:~/GitRepos/reconocedordebilletes$ git push
    Username for 'https://github.com': nanomorettiunc@gmail.com

    Password for 'https://nanomorettiunc@gmail.com@github.com': 

    Counting objects: 40, done.

    Delta compression using up to 4 threads.

    Compressing objects: 100% (19/19), done.

    Writing objects: 100% (24/24), 4.91 KiB | 0 bytes/s, done.

    Total 24 (delta 8), reused 0 (delta 0)

    To https://github.com/nanomoretti/reconocedordebilletes.git
   
    21863e9..58a3e5b  master -> master

Ahora necesitamos hacer un Pull Request para solicitar que se lleven los cambios al repo original de Javier.

El Pull Request se debe realizar desde el fork en el que estamos trabajando. Al haber agregado el repo original de Javier como repositorio remoto, la solicitud del Pull Request le llegará a él. 

Dicho Pull Request se realiza desde la página, en la parte superior hacemos click en la solapa Pull Requests. Una vez dentro hacemos click en New Pull Request y seleccionaremos el base fork, el head fork y las ramas correspondientes a cada uno que contengan los cambios a comparar. 


   

