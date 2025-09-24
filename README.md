# Linux
A quick reference for essential Linux commands covering package management, file handling, system monitoring, networking, and Vim shortcuts.

## Basic Commands:
```sh
sudo apt update, sudo apt upgrade  
sudo apt install <package>, sudo apt remove <package>  
sudo dpkg -i <package.deb>, sudo dpkg -r <package>  
```

## Packages:
```sh
unzip
sudo apt install links, links <URL/IP>
```

## Useful:
```sh
clear, CTRL+L, CTRL+U, CTRL+K, CTRL+Y, CTRL+A, CTRL+E  
history, !<command_no_in_history>, CTRL+R then type anything  
find . -type f -size +100k, find /home/ism -type d -size +100M, find / -name ls -print 2> /dev/null  
grep <"find_str"> <file.ext>, cat <file.txt> | grep "find_str" | wc  
ls | grep <file_ext>, grep -r <"text"> .  
tail <file>, tail <file> | wc, tail -f <file>  
grep "<text>" < <file>, echo "<text>" > <file>, echo "<text>" >> <file>, ls <file> 2> <error.log>
mkfifo <fifo1>, man ls > ls.dat, cat ls.dat | grep ls | wc -l &, sort < ls.dat | tee fifo1 | wc  // & -> run this process in bg, tee -> takes input from stdin, write data into file and stdout, mkfifo to create named pipe for IPC b/w related/unrelated processes  
date, cal, whoami, passwd, whatis <command>, man <command>  
```

## File Management:
```sh
pwd, ls, ls <d1>, ls <d1/*.csv>, ls -R, ls -R <d1>  
ls -l, ls -lh, ls -lh <d1>/<d2>  
cd, cd <directory>, cd <d1>/<d2>/<d3>, cd .., cd ../../../, cd -  
cd {start_char's} TAB TAB+TAB  
mkdir <directory-name>, mkdir -p <d1>/<d2>/<d3>  
touch <file.txt>, cat <file.txt>, wc <file.ext>, head <file.ext>  
mv <file.ext> <new_file_name.ext>, mv <file.ext> <directory/new_file_name.ext>  
cp <file.ext> <new_file_name.ext>, cp -r <directory> <new_directory_name>  
rm <directory/file>, rm -r <directory>, rmdir <directory>  
```
## Disk Management:
```sh
df, df -h, du, du -h, du -sh, du -sh *  
```

## Process Management:
```sh
top, htop, ps u, ps au, ps aux, ps aux | grep <software>, ps -e, ps -l, ps -u, ps -u root | more
fg <%job_id>, bg <%job_id>, jobs, Ctrl-Z, Ctrl-C    
kill -9 <process-id-of-software>, killall <software>, kill -l  
tail -f <file>, ps aux | grep tail, kill -9 <PID>  
```
## System:
```sh
cat /proc/cpuinfo, cat /proc/meminfo, cat /proc/<PID>/status  
cat /proc/<PID>/status | grep <text>  
watch 'cat /proc/841/status | grep voluntary' (executes command every 2s)  
watch -n 1 'cat /proc/841/status | grep voluntary'  
watch -n 1 'ls -l | wc'  
```

## Download Videos:
```sh
# Install youtube-dl  
sudo apt install python-pip -y  
sudo pip install youtube-dl  
youtube-dl '<yt_playlist_link>'  
```
## Ownership and Permission:
```sh
# Making directory available to group  
cd /, sudo mkdir /<directory_name>, ls -lh | grep <d_name>  
chown <your_username> <d_name>  

# Running bash file  
echo $PATH, which ls, ls -lh, chmod +x <bash_file>, ls -lh, ./<bash_file>  
rwx rwx rwx | owner group other  
```

<br/>

## Networking:
```sh
wget <URL>, ifconfig, nslookup <site.dom>, ping <site.dom/ip>  
netstat -ntlp, netstat -ntlp | grep <22>  
```
## Remote Access through SSH:
```sh
# Windows Client Machine: Putty  
# Linux Server in Physical Machine:  
sudo apt install openssh-server  
netstat -ntlp | grep 22  
ifconfig  
```

<br/>

## VIM:
```sh
# Install & Open  
sudo apt install vim  
vi <file.ext>  

# Insert Mode  
i  

# Command Mode  
ESC, :q, :q!, :w, :wq  
:set number, :<line_number>  

# Navigation  
0, SHIFT+G (end of the line), /<search_text>, n (next match)  
f<char> (go to character), f<char> then % (matching bracket)  

# Editing  
x, dw, dd, d<no_of_lines_to_delete>d, u, p, yy  
vi<symbol> (select text inside this)  
```

## Compiling C & C++ Program:
```sh
sudo apt install gcc
gcc file.c -o file
./file

sudo apt install g++
g++ file.cpp -o file
./file
```


# System Administration

## Run Process Even if Connection Breaks
```sh
nohup python3 script.py > script.log &
tail -f script.log
ps aux | grep script
kill -9 <PID>
```

## Other Concepts
- Passwordless Login (ssh-keygen, ssh-copy-id)
