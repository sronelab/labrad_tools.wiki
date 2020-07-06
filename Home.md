Welcome to the Sr1 labrad_tools wiki!

To get started, let's list the basic servers that you need to have running to run the machine.

First, make sure that yeelmo is alive. You can either ssh into yeelmo (shortcut "elmo" on yebigbird):

`ssh srgang@yeelmo.colorado.edu `

or open a labrad connection:

`import labrad`

`cxn = labrad.connect()`

`cxn`

The output of "cxn" should list "node_yeelmo" amongst its available servers.

Once you have verified yeelmo is alive, we need to start the various servers (`python server.py`) that enable us to talk to our hardware.

1) Opal Kelley server on yeelmo. `/labrad_tools.common/ok_server/`
2) RF server on yeelmo.`/labrad_tools.common/rf/`
3) Sequencer on yeelmo. `/labrad_tools.common/sequencer/`
4) Conductor on yeelmo. `/labrad_tools.common/conductor/`

