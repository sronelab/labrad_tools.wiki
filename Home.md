Welcome to the Sr1 labrad_tools wiki!

To get started, let's list the basic servers that you need to have running to run the machine.

First, make sure that yeelmo is alive. You can either ssh into yeelmo (shortcut "elmo" on yebigbird):
ssh srgang@yeelmo.colorado.edu 

or open a labrad connection:

`import labrad`
`cxn = labrad.connect()`
`cxn`

The output of "cxn" should list "node_yeelmo" amongst it's available servers.

Once you have verified yeelmo is alive, we need to start the various servers that enable us to talk to our hardware.

1) Opal Kelley server on yeelmo. Path: "/labrad_tools.common/ok_server/" Command: "python server.py"
2) RF server on yeelmo. Path: "/labrad_tools.common/rf/" Command: "python server.py"
3) Conductor on yeelmo. Path: "/labrad_tools.common/conductor/" Command: "python server.py"
4) 

