1. Download image with pre-installed dependencies and pre-compiled source code and
run/start ubuntu_16.04_x64-omega-clion.vbox : [link](https://drive.google.com/drive/folders/1BXNYzbzJdyiDQt3ECDVJ7BM7zcrHxcdm?usp=sharing) ; 
**This will save your time significantly. Otherwise you would have to complete Steps 1-6 of this wiki by yourself!**
**Guest minimal requirements to run:**
3500 MB of RAM(or configure swap once vm is running to have at least that amount of RAM in total) , 2 CPU Cores

    RAM Usage Brakedown:
    * System(QDirStat, htop, 3 Gnome terminals, PCManFM, OpenBox, tint2, lnav) - 190 MB
    * CLion with 10 *.cpp files open -  1570 MB(Total: 1760 MB )
    * Make running - 970 MB(Total: 1980 MB RAM + 750 MB swap or 2730 MB only RAM)
    * omegacoin-qt in debug mode running - 1140 MB(Total: 2900 MB RAM or 3230 MB if make is run in parallel)

2. Login as ubuntu user
**Sudo username:** ubuntu
**Sudo password:** ubuntu
**Root password:** ubuntu

3. On github go to https://github.com/omegacoinnetwork/omegacoin and press "Fork" in to right corner
so your own fork will appear here: https://github.com/omegacoinnetwork/omegacoin/network/members.
Your objective is to create/close as many useful pull request as possible here: https://github.com/omegacoinnetwork/omegacoin/pulls

4. start 30 day clion trial: ~/clion-2018.2/bin/clion.sh and open existing omegacoin project in clion.

5. Update code with latest changes from offical branch and wait for project to re-index

6. Configure remote url of your forked branch:  

7. Start omegacoind with debug configuration. Here you can start to play with code brake points and latest released version of the wallet. Introduce some code change that solve one of the issues or cards described here: https://trello.com/b/ZoeSmaeh/omega-governance , https://github.com/omegacoinnetwork/omegacoin/issues, https://github.com/omegacoinnetwork/omegacoin/pulls

8. Commit and push to your github forked repo: 

9. Create/Update pull request: 

10. Wait for code review to pass: 

11. If code review didn't pass you should repeat steps 7, 8 and 9(update you pull request with newer commits):
https://github.com/omegacoinnetwork/omegacoin/pulls

12. Once code review passed your commits will be merged into main omega wallet codebase and you can continue development from step 7
