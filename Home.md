Welcome to the dlive-midi-tools wiki!

This tool is from and for Allen & Heath dLive fans. I like prepping shows offline. The director software is awesome. But a channel list editor would be very nice. Having this in mind I started to study the midi/tcp document for dlive systems and saw the possibility to write and read names, colors and phantom power. Especially in Multi Console situations for example with FOH, Monitor, Streaming or Recording setups it would be nice to have a list and a tool available that can sync the dlive channels from a single source. The idea for this project was born. 

Additionally planned (not yet assigned)

- Theatre DCA Support
- Read back the dlive console parameters
- Export spreadsheets
- Commandline Mode
- Write Dante Naming config files

Features implemented:

2.13.x
- Extended consoles support (via Mixing Station)
- PDF Export / Print Channels

2.12.x
- new UI Design
- Spreadsheet / Input validator
- dark/light mode

2.11.x
- Input to Group Routing

2.10.x
- Enabled flag introduced


2.9.x
- UFX Name & Color Support

2.8.x
- dLive Director CSV Support for V2.00

2.7.x
- Write DAW Session(s) from current console settings

2.6.x
- Tracks Live Support (Template Generation)
- Possibility to disable track coloring
- Channel to Main Mix Assignments
- Bypass feature for DCAs and Mute Groups added

2.5.x
- Bypass feature for sockets and channels (e.g. bypass mute for ch1)
- Option to disable the default track numbering in Reaper templates
- Option for custom prefix in Reaper templates
- Option for master recording in Reaper templates

2.4.x <br>
Naming & Coloring of..
* DCAs
* Groups
* Auxes
* Matrices
* FX Send & Returns

2.3.x
- Gain Support
- HPF Filter Support
- Fader Level Support
- DCA Support
- Mute Groups

v2.2.x
- Avantis Support
- Recording & Record Arm introduced
- Connection data persistence added
- Logging improved
- Reaper template target directory improved

v2.1.x
- Write option to dlive
- Create Only Reaper Session option added
- Writing to Director testet
- Message added when unsupported characters are given

v2.0.1
- Main Output Patching in Reaper template removed

v2.0.0
- Support DX Expanders
- PAD support
- Mute support
- Create Reaper Recording Session Template from channel list for Virtual Soundcheck
- Binary standalone executable for Windows/MacOS

older releases
- Logging (v1.5.x)
- Progress bar (v1.5.x)
- xlsx Format support (v1.6.x)
- color support in excelsheet (v1.6.x)
