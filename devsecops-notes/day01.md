basic command line in linux

pwd : where you're at currently
ls: list 
ls -la: list in detail
cd: to move to other dir

mkdir: to create a dir
mkdir -p lab1/{...,...,...,} :create many subdir
ls -R lab1: list all in lab1 even files in subdir

echo "..." : display message
echo "..." > lab1/src/hello.txt : write message in hello.txt file
cat lab1/src/hello.txt: to read file hello.txt
nano lab1/src/noted.txt: to write a note in noted.txt file (ctrl + O+ NEXT to save, and ctrl + X to exit)

cp lab1/src/hello.txt lab1/backup: to copies hello.txt form src to backup 
mv lab1/backup/hello.txt lab1/backup/hello-old.txt: to rename the file
rm : remove file only
rmdir: remove dir only

find lab1 -name "hidden*": to find a find relate to that keyword
grep -r "secret" lab1 : to find a keyword in file within lab1

