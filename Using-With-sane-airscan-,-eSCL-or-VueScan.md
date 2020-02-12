AirScan and sane-airscan are two unrelated projects however there are benefits of using them both together on a linux machine. 

For users of OSX or Windows, you may want to try using this software with VueScan. Vuescan is a commercial product and beyond the scope of this Wiki.

AirScan (this project) will support your scanner and work as a basic eSCL Protocol converter, allowing the host to translate commands between the scanner and eSCL protocol on your network. 

There are free and commercial programs such as sane-airscan and VueScan that will detect the Scanner/Host computer running AirScan's eSCL and use the scanner for any computer on the network. Vuescan runs on OSX, Windows, or Linux. V9.6.41 Linux testsed, as well as similar Windows version..

sane-airscan is a SANE back-end that uses an eSCL protocol scanner (or this project, AirScan). More info and downloads: https://github.com/alexpevzner/sane-airscan. The two work together to give you a SANE back-end for these scanners. Together these to packages will gve you SANE compatibility for the s400w scanners supported by AirScan.

It is highly recommended  that you first get AirScan (this project) working buy way of the Web GUI , before trying to implement sane-airscan or Vuescan. 