**Just writing (raw) here stuff done while building the scratch env. **

``----``
``wget https://github.com/CodeClubLuxembourg/codeclub-scratch-mod/releases/download/v1.0.0/scratch-gui-build.tar.gz``
``cd /var/www/html/``
``sudo mkdir scratch``
``cd test/``
``tar -xzvf ../scratch-gui-build.tar.gz ``
``sudo mv scratch-gui/build/* /var/www/html/scratch/``
``cd scratch-gui/build/``
``cd /var/www/html/scratch/``
``cat /var/log/apache2/error.log``
``rm scratch-gui-build.tar.gz ``
``scp michael@192.168.178.192:/home/michael/scratch/codeclub-scratch-mod/scratch-gui-build.tar.gz .``
``---``

``pi@plottybot:~/test/t $ ls``
``scratch-gui``
``pi@plottybot:~/test/t $ rm -r scratch-gui/``
``tar -xzvf ../scratch-gui-build.tar.gz``
``tar -xzvf ../scratch-gui-build.tar.gz ``
``scratch-gui/build/``
``scratch-gui/build/index.html``
``scratch-gui/build/lib.min.js.map``
``scratch-gui/build/extension-worker.js.map``
``scratch-gui/build/static/``
``scratch-gui/build/static/assets/``
``scratch-gui/build/static/assets/e195e0b2926dc575a8f05c44ab9eb2d4.png``
``scratch-gui/build/static/assets/10a6126b7bc54305463d0488d7b8c67e.svg``
``scratch-gui/build/static/assets/ed8a6dddc7b55ce8a0bcaee2d3affb80.png``
``scratch-gui/build/chunks/uk-steps.js``
``scratch-gui/build/compatibility-testing.html``
``pi@plottybot:~/test/t $``
``pi@plottybot:~/test/t $ sudo rm -r /var/www/html/scratch``
``pi@plottybot:~/test/t $ sudo mkdir /var/www/html/scratch``
``pi@plottybot:~/test/t $ sudo mv scratch-gui/build/* /var/www/html/scratch/``
``pi@plottybot:~/test/t $ sudo poweroff``

``------``

``michaelstilmant@Michaels-Mac-mini ~ % scp michael@192.168.178.192:/home/michael/scratch/codeclub-scratch-mod/scratch-gui-build.tar.gz .``
``michaelstilmant@Michaels-Mac-mini ~ % cd Desktop/codeclub/plottybot ``
``michaelstilmant@Michaels-Mac-mini plottybot % ls``
``git					plottybot.psd				plottybot_blok.png``
``gondola_plottybot_2023-01-31.img	plottybot.svg				scratch-gui-build.tar.gz``
``plottybot-origina.png			plottybot_2021-04-22.img		test``
``plottybot-small.svg			plottybot_arm.png			ubuntu-22.04.3-live-server-amd64.iso``
``plottybot.png				plottybot_base.png``
``michaelstilmant@Michaels-Mac-mini plottybot % mv scratch-gui-build.tar.gz scratch-gui-build_1_0_0.tar.gz``
``michaelstilmant@Michaels-Mac-mini plottybot % scp michael@192.168.178.192:/home/michael/scratch/codeclub-scratch-mod/scratch-gui-build.tar.gz .``

``----``
``michaelstilmant@Michaels-Mac-mini plottybot % ssh michael@192.168.178.192``
``michael@nestor:~$ ``


