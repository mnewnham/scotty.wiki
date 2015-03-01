### 20 year update
* The graphics format [XBM](http://en.wikipedia.org/wiki/X_BitMap) is pretty unusual, and very few tools these days can create them. Most browsers have dropped support for displaying them. A good free tool for handling them is [XnView](http://www.xnview.com]
* The graphical interface makes a lot of use 3 button mouse functionality. A mouse with a scroll wheel that has click functionality supports middle mouse functions.
* The graphical interface looks very dated.
* Printing within the application only supports postscript printers
* Some of the tools supported (who remembers fingerd and X25?) are obsolete. 
* When this guide was written, a 64K line was high speed broadband so the document is pretty much plain text. 



## 
[![Index](icons/index.xbm)](#index)
<A NAME="definit">Document Definition</A>

<P>
This document is defined as:
<P>
A primer in the creation of a network and systems administration tool using 
the graphical interface of Tkined as a front end to Scotty. It is based on version
1.3.4 of tkined. It was originally called "Getting started with Tkined and Scotty"
but the title was a little misleading.
<P>
There are no references in this document to:

There are references to:

The primer is aimed at administrators who have recently acquired and 
successfully compiled the tkined/scotty application suite. It assumes no 
ability in programming and no understanding of the way in which the underlying 
software performs monitoring tasks.

* * *

## 
[![Index](icons/index.xbm)](#index)
<A NAME="acknow">Acknowledgements</A>

<P>
This document was written by Mark Newnham. Any 
opinions, wild inaccuracies etc in this document are my own and do not reflect
those of my employer or anyone connected with the Tkined/Scotty project..
<P>
Tkined/Scotty were written principally by Juergen Schoenwaelder plus others. See the tkined README and ChangeLog for a 
list of contributors.
<P>
You may distribute this document in any way you please. If you include it with  
anything else, or have comments, ideas or criticisms. please let me know. I 
would appreciate my name being acknowledged in any re-write. Thanks :)
<P>
Any trademarks are the properties of their respective owners.

* * *

## 
[![Index](icons/index.xbm)](#index)
<A NAME="introdu">Introduction</A>

<P>
"Getting Started with Tkined" makes a certain number of assumptions:

The idea behind this guide is to show how easy it is to put together an 
effective systems monitoring tool in a short period of time, using the most 
basic features of Tkined. There are many features in the software that
will not even be discussed in this document. 
<P>
The document is based on my experiences of setting up Tkined, to
monitor my systems environment. The system that I am monitoring has the 
following components:
<P>
9 sites linked together by Cisco routers over either Frame Relay or 64k lines

<P>
There are no discussions of specific platform issues, although I will make 
references to platforms I know by way of example.  There may also be simple 
monitoring techniques for equipment I do not have. If you know any, let me 
know.

* * *

## 
[![Index](icons/index.xbm)](#index)
<A NAME="whatcan">What can Tkined do?</A>

<P>
The cornerstone of systems monitoring is of course, TCP/IP, so once you have 
got TCP/IP loaded onto something, you can monitor it in some fashion or 
another. Even if this only means knowing that the system is down before some 
irate manager tells you, you are already streets ahead. 60% of monitoring is 
simply knowing that something is down before anybody else, and being able to 
say "I know it's down, we're working on it". Setting up monitoring such as 
this is very simple with Tkined.
<P>
Hubs and routers and other bits of equipment can often give lots of very 
useful information about themselves, either when asked, or by sending out 
messages to designated systems. Tkined can be set up to automatically 
monitor these systems, and produce alerts where necessary.
<P>
Systems that support TCP/IP can often be made to yield lots of useful 
information about themselves on a real-time basis, via a variety of in-built 
tools. Tkined can interrogate this systems and display the information
they provide in an easily understandable fashion.
<P>
For the marginally more advanced, a few basic shell scripts plus some inbuilt 
UNIX commands or a simple C program gives the opportunity for custom 
monitoring of your own applications. These can be easily integrated into 
Tkined.
<P>
Above all, Tkined provides this system based on a graphical 
representation of nodes and networks. A single screen can show an overview
of a World-wide network, with detail provided by expanding network groups
on the screen.
<P>

Lets Build an application.......
<P>
you need to do anything that starts ->
<DT>You also need to get a few IP addresses of some things you want to monitor.

* * *

## 
[![Index](icons/index.xbm)](#index)
<A NAME="mouse">Basic Mouse Control Terminology</A>

<P>

<P>

* * *

## 
[![Index](icons/index.xbm)](#index)
The Canvas

<P>
Is that the correct X terminology? who knows... what you should have in front 
of you is a screen with a menu bar with the following options:-

 If the Tools option is missing you have a problem with Scotty. 
<P>
Down the left hand side of the screen is 

We also have a nice blank bit on the middle to build a network diagram. I'll
call this the workspace.
<P>
-> Select:  the television screen.

-> LMB Click:  somewhere on the workspace.

<P>
The icon appears on the workspace with the name node0.  
<P>
-> COO:		the equipment object you have just created.

-> RMB Click:	
<P>
a pop-up menu appears beside the equipment object, create attribute,edit all 
attributes, label with attribute.
<P>
-> RMB Drag:	the cursor to "edit all attributes"
<P>
-> fill in the name(in the name field) and the IP address (in the address 
   field)

-> LMB Click:	on "Set values" button.

<P>
**
**TIP** The name you give it does not have to correspond to it's defined Host
name. Tkined always uses the IP address, and cross checks it on DNS or
the Hosts file.
**
<P>
Your equipment object is now labelled with the name you have given it. 
<P>
-> LMB Click:	"Select" (on left of screen).

-> LMB Click:	on object you have created.

<P>
The equipment object should now have a little square at each corner. This 
means it is selected.
<P>
-> LMB Click:	"Tools" (on menu bar)

-> LMB Click:	"IP Trouble" (on pull-down)

<P>
IP-Trouble should appear next to tools on the menu bar
<P>
-> LMB Click:	"IP Trouble" (on menu bar)

-> LMB Click:	"Ping" (on pull-down)

<P>
You should get an "IP Trouble" window appear, with either a Round Trip Time 
(rtt) or "unreachable". If you have an rtt time you are ready to start 
monitoring. If you get unreachable check the IP address of the object.

* * *

## 
[![Index](icons/index.xbm)](#index)
<A NAME="basicip">Basic IP Monitoring</A>

<P>
-> LMB Click:	"Tools"

-> LMB Click:	"IP Monitor" (on pull down)
<P>
IP Monitor appears on the menu bar

<P>
-> LMB Click: "IP-Monitor"

-> LMB Click: "Check Reachability"

<P>
You are now monitoring that piece of equipment! Get a friendly user to 
disconnect that piece of equipment from the network. The icon flashes. Get 
them to reconnect the equipment. The icon stops flashing. Amazing, dude. 
<P>
Repeat this for every piece of equipment in your network. Easy, isn't it. But 
now you say, "I am not monitoring televison screens, but a CISCO router".
<P>
-> LMB Click:	Select

-> LMB Click:	The object that represents your CISCO router.

-> LMB Click:	Icon (On menu bar)

-> LMB Click:	Node

-> LMB Click:	Network Device

-> LMB Click:	Cisco

<P>
Your node now shows a jolly nice (but simple) picture of a Cisco router.  
<P>
-> Experiment with the different pictures in the ICON set.
<P>
To change the colour of an object,

->Select the object to colour.

->LMB Click:	"Icon" (on menu bar)

->LMB Click:	"Color" (on pull-down)

->Select the colour of your choice

<P>
**
**TIP** Colour change works for any type of object.
**
<P>
For Information on how to create and use your own icons, see section on 
[creating icons](#icons).
<P>
By now, you might have 20 or more icons on the workspace, and things are 
getting a little complicated to understand, so we can tidy up the work space 
by grouping some items together.
<P>
-> LMB Click:	The cloud on the left hand side. In fact this is the GROUP 
		object so thats what I'll call it from now on.
<P>
-> LMB Click:	On workspace. The Group object appears.

-> RMB Click:	On Group object. The attributes pop-up appears.

-> RMB Drag: 	to "Edit all attributes". Lets call it "Corporate HQ" or 
		something.

-> LMB Click:	On save values. 

<P>
Now we can add objects to the group.
<P>
-> LMB Click:	"Select"

-> LMB Click:	Group Object

-> SLMB Click:	Any equipment objects you want to add to group

<P>
Note that all the objects we have clicked on are selected.
<P>
-> LMB Click:	"Structure" (on menu bar).

-> LMB Click:	"Join Group" (on pull down).

<P>
Note how the equipment objects disappear.

-> LMB Click:   "Select"

-> LMB Click:	The Group object

-> RMB Click:	The popup menu appears.

-> RMB Drag:	cursor over "Expand Group"

<P>
The Group object disappears, the equipment objects within those groups 
reappear surrounded by a box, labelled the same as the group object.
<P>
-> RMB Click:	Any part of the group box. A pop-up menu appears.

-> RMB Drag:	"Collapse Group". The equipment objects disappear and are 
		replaced by the group object.

<P>
Get your friendly user to disconnect the same piece of equipment from the 
network. The group icon flashes. Get them to reconnect the equipment. The 
group icon stops flashing after a short time. Really Amazing, dude.  
<P>
We can make the group a bit neater now by creating a network to join all these
objects to. 
<P>
-> LMB Click:	The thick bar on the left hand side. This is the "Network" 
		object.

-> LMB Click:	In the workspace. Now move the cursor to the right. A line is 
		drawn in the workspace.

-> LMB Click:	The line becomes thicker with the name "network0"

-> COO	    :	Any part of the Network object.

-> RMB Click:	Pop up menu appears.

-> RMB Drag:	Edit attributes. Edit the name and the network address.

<P>
Add the network object to the group you created using the technique described 
earlier. Note how the expanded group grows to accomodate the network object.
<P>
Expand the group. We can now tidy the group by moving the network objects 
closer to the network object.
<P>
-> LMB Click:	"Select"

-> LMB Click:	A network object

-> MMB Drag:	The equipment object to a suitable place

<P>
We can join the equiment object to the network object.

<P>
-> LMB Click:	The thin line on the left hand side.

-> LMB Click:	Over the equipment object

-> LMB Click:	Over the network object.

<P>
The equipment is now attached to the network. Repeat this exercise for the 
rest of your equipment objects. There is no need to join these to the group, 
they will be automatically grouped where necessary.
<P>
It's about time we saved our work, 
<P>
-> LMB Click:	"File" on the menu bar.

-> LMB Click:	"Save" on the pull-down menu. 

-> Fill in the name of the file you wish to create.

<P>
If we were to close our session, then restart it, the IP monitoring will be 
automatically restarted when we reload our file.
<P>
**
** TIP ** You can use this method to signify connections between Networks. If
each network is grouped and 2 objects from different groups are joined 
together, the interconnection between them will remain visible even if the
groups are collapsed.
**

* * *

## 
[![Index](icons/index.xbm)](#index)
<A NAME="advanip">Slightly More Advanced IP Monitoring</A>

<P>

About the only other thing we can do with IP monitoring is use the ping time
as an indication that there is a problem with the network. This is especially
true in a WAN environment,where a high ping time to a distant host may 
indicate an overloaded WAN. We may also want to modify the action the system 
takes when a host becomes unreachable.
<P>
-> LMB Click:	"IP Monitor" (on menu bar)

-> LMB Click:	"Modify Monitor Job". A list of Current monitor jobs appears

-> LMB Click:	A Job to modify

<P>
A Box appears with the following options.

<P>
In order to get a view on how the ping time to a specific host is changing,
we can graph the responses we get. 
<P>
->LMB Click:	On equipment object we want to monitor.

->LMB Click:	"IP Monitor" (on menu bar)

->LMB Click:	"Round Trip time" (on menu bar)

<P>
A box is displayed close to the equipment object. This box is called a 
"stripchart". The box is gradually filled in left to right, with the ping time.
This is useful for monitoring changes over a period of time. We can add the 
same thresholds as the above  example.
<P>
Note that it we have created the stripchart against a host we are monitoring
with the "Check Reachabilty" option, we now have 2 jobs monitoring the same
piece of equipment. We should delete off the first one. 
<P>
->LMB Click:	"IP Monitor" (On menu bar)

->LMB Click:	"Modify Monitor Job" (On pull down) 

->Select the Job to Remove

->LMB Click:	"Kill Job"

<P>
The monitor job is now deleted.

* * *

## 
[![Index](icons/index.xbm)](#index)
<A NAME = "snmp">SNMP (Simple Network Management Protocol)</A>

<P>

SNMP (Simple Network Management Protocol) is a standard method of retrieving
information about a system in an IP environment. The amount of information 
retrievable depends on the manufacturer of the network equipment. The rules of
defining SNMP are extremely complex, but understanding SNMP is not necessarily
a prerequisite to using it. Just understanding a few basic rules is enough.
<P>
SNMP aware systems communicate with management stations in 2 ways. 
<P>

<P>
The information that can be supplied is defined in "Management Information 
Bases" (MIB) and a simple rule is that for a management station to understand
the messages sent to it, it must know about the MIB that is being used to 
transmit this information. The MIB contains a set of variables, with unique
names. These variables have a number of attributes, such as the type of 
variable, e.g integer,string etc.
<P>
There are 2 different types of MIB. 
<P>
The first is a set of generic pieces of information such as the physical 
location of a piece of equipment e.g "3rd Floor Head Office". This would have
been set up when the equipment was installed, either by modifying a 
configuration file on a computer system, or by plugging a terminal device into 
the management port of a Hub,Router or other piece of network equipment. The
MIB which defines this information is called "MIB-2", and a request for MIB-2 
information is made exactly the same way for all pieces of equipment. The 
variable which stores information about the physical location of the system
is called "sysLocation". Systems may offer full or partial support for this 
MIB 
<P>
The second type of MIB is called an "Enterprise" MIB, and the information 
defined in this is unique to a manufacturer (Not normally a piece of equipment).
<P>
To be able to access this information, we must have the Enterprise MIB 
available on our management station. See the section on adding extra MIBs for
information on obtaining and installing MIB files.
<P>**
** TIP ** Although MIBs can contain huge numbers of variables, in general the
number of variables which offer valuable and useful information to the 
Systems administrator is often small. Documentation on Enterprise MIBs is 
generally poor or non-existent, so the general technique is "suck it and see".
**

* * *

## 
[![Index](icons/index.xbm)](#index)
<A NAME = "basicsn">Basic SNMP Monitoring (Trap receiving)</A>

<P>
->LMB Click:	"Tools"

->LMB Click:	"SNMP Monitoring" (on pull down)

<P>
The SNMP-Monitor menu item appears on the menu bar.

<P>
->LMB Click;	SNMP-Monitor (on menu bar)

->LMB Click:	"Trap Sink"

<P>
A window appears titled "Listen for SNMP trap messages". With an option to 
listen for SNMPv1 messages. click on listen, then accept.
<P>
At this point, you are probably going to have to get up from your desk, arm 
yourself with a portable pc and some RS232 cables and get to know the internal
setup of a piece of networking equipment. An obvious example of this is a 
SNMP manageable hub. Somewhere in the internals of the hub there is going to
be definable parameters, you need to ensure that the hub has it's own
allocated IP address and that the  "SNMP Trap receiver" is the IP address of 
your monitoring station. You will probably need to reinitialise the Hub when 
you have finished. 
<P>
If you are very lucky, when you sit down again, you will see that a window
titled "SNMP Trap" has appeared on the screen, with  the IP Address of the hub
plus information like "cold start" or other message. This should be case, 
because "Cold Start" information is held in MIB-2 information and 
Tkined already knows about this.  If it hasn't, try physically 
resetting the equipment This really ought to generate a "Cold Start" SNMP 
trap. If this doesn't happen, check the setup on the hub, paying particular 
attention to the IP Configuration of the hub, IP addres,netmask,routing 
information.  
<P>
Once you have received the "Cold Start" trap and installed the Enterprise MIB 
for that particular manufacturer, you know that you can receive any other trap
sent from that piece of equipment. Hubs often send out "Jabber" or
"Segmentation" traps, which can indicate a problem with network cabling or 
workstations attached to the hubs. If you have a poorly performing network 
with large numbers of collisions, this could give you clues as to where to 
start looking.

* * *

## 
[![Index](icons/index.xbm)](#index)
<A NAME = "advansn">Slightly More Advanced SNMP Monitoring (Querying Variables)</A>

<P>
We can start monitoring SNMP variables, without really knowing anything about
how SNMP works, we just need to know which ones we can monitor, and how.
<P>
-> LMB Click:	"Tools" (on menu bar)

-> LMB Click:	"SNMP Tree"

<P>
This then opens the SNMP Tree window. The top menu shows File,MIB-2,SNMPv2,
Enterprises,Bookmarks,Options and a couple of Space Invaders.
<P>
-> LMB Click:	"Enterprises"
<P>
A pulldown menu is now going to show the MIB tables available for specific 
manufacturers. If you haven't got the manufacturers listed that you want, 
now is the time to sidetrack off to the "loading extra MIBs" section.
<P>
Select a MIB that relates to a piece of equipment that you are using. A "tree"
appears on the workspace, with Boxes containing incomprensible names, linked
together left to right, by lines, with the branches expanding towards the 
right.
<P>
-> COO:		Any of the Boxes on the workspace

-> RMB Click:	A pop-up window appears

-> RMB Drag:	To "Describe  <variable name>"

<P>
A window appears with the following informmation.

<P>
> <SAMP>
> Object Type:
> 
> Object Identifier:
> 
> Object Access:
> 
> Access:
> 
> Syntax:
> 
> File:
> 
> </SAMP>
<P>
Followed by a description of the variable.
<P>
The object access is important here, because if it says NOT-ACCESSIBLE we 
can't monitor it.  However, if the variable synatax is INDEX, it will allow 
you to query the whole of the tree below it. As an example , see the 
"hrStorageEntry" variable on the MIB-2 tree.  Use the method above to 
investigate a few of the variables. If you can find one that has a syntax of 
GAUGE then this is definitely something that we can monitor. On the HP MIB for 
example, there is a variable called "SystemBAvail" and the description is 
"Disk blocks available to non super-user". This looks like something useful, 
so lets have a look to see what it does.
<P>
Go back to the main tkined canvas. 
<P>
-> Select a host that you wish to SNMP monitor. ( The manufacturer must match 
the enterprise table. i.e you can't monitor Cabletron Hubs with a Synoptics 
MIB variable).
<P>
LMB Click:	"SNMP-Monitor"

LMB Click:	"Monitor Variable"

<P>
A window appears "Tell me which variable I should show you". In the box is
"ip.ipForwarDatagrams". Erase this and type in the name of the variable you 
have chosen to try to monitor. It is important to type the name of the 
variable correctly, if the name of the variable is SystemBAvail, then 
systembavail or SYSTEMBAVAIL are not acceptable, and you will receive an error 
message telling you that the variable is unknown.
<P>
If you receive a message, something like "Authentication Failure", you do not
have the right to query the SNMP table of the particular piece of equipment. 
You should check the configuration of the piece of equipment, especially 
regarding the "SNMP communities" and the access defined .
<P>
If all is well, then one or more stripcharts should appear on the screen, 
close to the icon of the system you are monitoring. If for example you are 
monitoring disks, then you will get one box for each disk on the system. A 
router may display a box for each of the interface cards if you had decided to 
monitor interface throughput. The stripcharts themselves will be overlayed 
and therefore impossible to read.
<P>
->LMB Click:	Select a box

->MMB Drag:	The stripcharts to a suitable location.

<P>
Repeat this for all the other stripcharts.  The title of the stripcharts will 
show the name of the variable being monitored, an indication of the item being 
monitored and a value. for example
> <SAMP>	
> 	SystemBAvail 102223020222 20304
> </SAMP>

In this instance, this means that the disk with the serial number 102223020222
has 20304 Blocks available. We can watch the value change as it is updated 
every 60 seconds, with the stripchart gradually filling left to right. 
We are already showing some pretty useful information here, but it
would be even better if we could

First, lets produce a report of all the values of queryable variables on that
piece of equipment.
<P>
->Select the equipment object.

->LMB Click:	"Tools" (on menu bar)

->LMB Click:	 "SNMP Trouble" (on pulldown) 
<P>
The "SNMP Trouble" item appears on the menu bar.

<P>
->LMB Click:	"SNMP Trouble" (on menu bar)

->LMB Click:	"Walk MIB tree" (on pulldown)

<P>
A window appears titled "Walk MIB tree", with a value MIB-2.  Clear this and 
type in the "enterprise" name for the MIB e.g cisco,hp,novell. A scrolling 
window will then appear showing all the values of the queryable variables on 
that piece of equipment. Warning! this can be a quite long list, its easiest 
to print it.  
<P>
-> Select "File" on the "Walk MIB tree" window.

-> Select "Print"

-> Enter any further print options on the print window.

<P>
The report shows us the queryable variables and their values. In this instance
we might see the lines 
> <SAMP>
> 	SystemDiskID 102223020222 /usr
> 
> 	SystemDiskBSize 102223020222 1k
> 
> 	SystemBAvail 102223020222 20400
> 
> </SAMP>

This indicates that the /usr file system has 20400 1k Blocks in free space
<P>
On the main workspace.
<P>
->LMB Click:	"Text" on left side of screen

->LMB Click:	Close to the stripchart we have created

<P>
Type in some text relating to the object we are monitoring, such as "/usr" for
a file system, or "Interface if1" for a router interface card.
<P>
We can join text and stripcharts to groups in exactly the same way as other 
objects.  They will collapse and expand as before. Save the work. When you 
close and restart tkined, the monitoring jobs will be restarted automatically.
<P>
Now we have a realtime monitor of our environment, lets add in a warning 
threshold to indicate a problem. 
<P>
->LMB Click "SNMP Monitor"

->LMB Click "Modify monitor Job"

->Select the Job you want to modify

<P>
Note that there is a single monitor job monitoring all the disks or interfaces
or whatever on the piece of equipment. 
<P>
A window appears titled "Modify monitor Job". the following items appear.
<P>
> <SAMP>
> Interval time:
> 
> Rising Threshold:
> 
> Falling Threshold:
> 
> Action Syslog/Flash/Write
> 
> </SAMP>
If we wanted to get a popup message if the disk space got below 20000 1k 
blocks we would type in 20000 in the "Falling Threshold" and click on the 
"write" button.  Alternatively, to monitor router traffic we could enter a 
rising threshold, to warn us if traffic went over a certain level. 
<P>
->Enter the required threshold variables.

->Select a required action.

->LMB Click:	Accept values.

<P>
It is important to point out at this point that the threshold you have set is
applied to all the items in the monitoring job you have set up, so if you are 
monitoring 6 disks they will all be monitored with a minimum threshold of 
20000 blocks. However, if 2 of those disks always run with about 15000 blocks 
free space, they are going to start flashing, writing messages on pop-up 
screens etc. You need to modify the thresholds for those 2 disks individually.
Now that you have created a default, you can do this. 
<P>
->Select the stripchart that you want to modify.

->RMB Click:	Popup appears

->RMB Drag:	Drag to Edit all attributes.

<P>
Note that the attributes window now includes a threshold field. Modify this 
field as required. This change is only applied to the individual stripchart.
<P>
**
**TIP** You can only apply a theshold to an individual stripchart after you 
have setup a default for the job.
<P>
**
Another problem you might encounter is that the stripchart immediately shows
black and white stripes when you create it. This means that the scale defined
(default 0-100) is not large enough to accomodate the value displayed e.g 
20000

<P>
->Select the stripchart

->RMB Click:	popup appears.

->RMB Drag:	Cursor to "scale attributes"

<P>
A small slider appears to the left of the stripchart.

<P>
Drag the slider up and down and see how the scale changes. Select a suitable 
scale.
<P>
**
** BUG? ** You cannot select a value greater than the value currently 
displayed in the stripchart.
**
<P>
Any scaling changes and threshold changes made are saved when you save the 
workspace.
<P>
We now have real time monitoring of the performance of our systems in place. 
<P>
**
** TIP ** Although you can use the "name" attribute to label a stripchart, the
next time you reload the chart, the name attribute will be overwritten by the
SNMP variable attribute.
**

* * *

## 
[![Index](icons/index.xbm)](#index)
<A NAME = "basicsl">Basic syslog Monitoring </A>

<P>
This is the point at which we can start monitoring the basic information that
UNIX (and maybe other) systems produce on their own, without the need for that
difficult to understand SNMP stuff. Have a look in the file <VAR>/var/adm/syslog</VAR> or 
eqivalent. All the information that appears in here, we can redirect to 
Tkined, and monitor it more closely. UNIX also includes a feature in 
syslogd to forward any information received into syslog to another system. 
Check out the following man pages for more info on how to set this up:
<P>

<P>
So you can redirect all the information from all your syslog files to a single
point (the syslog file on your monitoring station), and monitor them from that
point.
<P>
-> LMB Click:	"Tools" (on menu bar)

-> LMB Click:	"Event Filter" (on pull down)

<P>
The "Event" item appears on the menu bar

<P>
-> LMB Click:	"Event" (on menu bar)

-> LMB Click:	"Connect" (on pull down)

<P>
A window appears with following options
> server:	bayes.ibr.cs.tu-bs.de
> 
> port: 8567
> 
> use:	server/file
> 
> file:	/var/adm/messages
<P>
-> LMB Click:	the "File" button

-> Enter the name of your syslog file.

<P>
**
 ** UNIX SYSTEM SETUP ** You need to direct all of your syslog messages to 
a single file e.g /var/adm/syslog. You cannot use the feature of splitting 
syslog messages based on level. To be able to do this, you need to install 
the modified syslogd program (see advanced syslogd monitoring).
**
<P>
-> LMB Click:	"set values"

-> LMB Click:	"Event" (on menu bar)

-> LMB Click:	"Create Filter"

<P>
A "Create Filter" window pops up with a filter name "Temporary Filter"

<P>
-> LMB Click:	"set values"

<P>
You have now set into action a basic syslog monitoring tool.

<P>
-> Go to unix, type something like: <P>
<SAMP>logger "My life has become more complete since I started using tkined"</SAMP>
<P>
As soon as you press return, A window should pop up on the screen titled
"Temporary filter" with all the information required, such as host,time and 
message.  If it doesn't, check the syslog file for the message you have just 
typed. If it doesn't appear, check your syslogd configuration for message 
level recording.
<P>
**
 ** TIP ** get to know the  logger command. It is the simplest way to pass
custom inforation to Tkined. 
**
<P>
an obvious example is backup reporting so you can script up:
<P>
> <SAMP>
> <PRE>
> if (return code = 0)
> 		logger "Backup completed successfully"
> else
> 		logger "Backup Failed!!!!!"
> 
> </PRE>
> </SAMP>
or:
> <SAMP>
> 	cat /etc/passwd | logger	
> </SAMP>
<P>
We can see later how we can apply different actions to different types of 
messages.
<P>
**
** TIP ** Printers and Multiprotocol print servers often support the syslog 
feature, so you can direct printer intervation, paper out messages straight to 
your monitoring system without worrying about those needlessly complicated 
MS Windows printer monitoring packages.
<P>
** BUG? ** You cannot currently save filters in tkined. If you close and 
re-start your application, you will need to re-enter the events you create. 
You can, however, manually insert the definitions for your filters in the  
tkined.defaults file. Before doing this it is best to create your own defaults 
file.
**
<P>
copy the $TKINED_HOME/tkined.default file to $HOME/.tkined/tkined.default. 
Tkined always looks first for this file when starting up. Add the 
following lines at the bottom of the .tkined file.
<P>
> <SAMP>
> !
> 
> event.server:
> 
> event.port:
> 
> !
> 
> event.filter1.name:	Default Filter
> 
> event.filter1.host:
> 
> event.filter1.level:
> 
> event.filter1.facility:
> 
> event.filter1.process:
> 
> event.filter1.message:
> 
> event.filter1.action:
> 
> event.filter1.status:	active
> 
> event.filter1.highlight:false
> 
> event.filter1.report:	local
> 
> </SAMP>
<P>
This will ensure that all events are passed from syslogd to Tkined. 
We will look at more sophisticated filtering in the next section.

* * *

## 
[![Index](icons/index.xbm)](#index)
<A NAME="advansl">Slightly More Advanced Syslogd Monitoring</A>

<P>
Syslog monitoring is the easiest way we can add custom monitoring into our 
applications. This gives us an opportunity to immediately add value to the 
basic package.  Lets take as an example, we have an Oracle package running on
a UNIX system, and we want to monitor the log file from the Database server.
We could do it by buying HP Openview + the Oracle extensions = $$$$$$$
or we could do it by writing a script that says something like
<P>
> <SAMP>
> 	tail -f oracle.log | logger -t oracle
> </SAMP>
<P>
and run it as a background job. Any messages being written into the oracle
log file will be immediately passed into the syslog system, and displayed on
the monitoring station. Another easy way of using this is by simple C programs
which use the <syslog.h> functions. (read the man page on syslog).  This gives
you the opportunity to utilise the facility and level features in the syslog
environment. so taking the above example, we could write a program which
accepted data on the stdin, searched for the word "error" and then wrote 
directly to syslog, passing a facility and level. So the script would be 
<P>
> <SAMP>
> 
> 	tail -f oracle.log | mylogger 
> </SAMP>
<P>
Any messages would be passed through with a level of "info", unless they
contained the string "error", in which case they would be passed through with
a level of "error"
<P>
Take make best use of this, you need to obtain the replacement syslogd program
available from 
[ this site](ftp://ftp.cs.tu-bs.de/pub/local/tkined/contrib) 
which allows the use of facility and level features inside event monitoring.
<P>
Assuming we have done this, lets now create filters to give different 
responses to the above scenario:
<P>
LMB Click: 	"Event" (on menu bar)

LMB Click: 	"Create Filter" (on pulldown)

<P>
->Filter Name:	"Oracle Info"

->Host Name:	IP Address (or Hostname including domain)

->Level:	info

->Process:	oracle (assuming that is the process 'tag' we are using

->Select Accept Values

<P>
LMB Click: 	"Event" (on menu bar)

LMB Click: 	"Create Filter" (on pulldown)

<P>
->Filter Name:	"Oracle Errors"

->Host Name:	IP Address (or Hostname including domain)

->Level:	error

->Process:	oracle (assuming that is the process 'tag' we are using

->LMB Click:	Flash Icon

->Select Accept Values

<P>
The scenario is now that all messages received from Oracle will be displayed 
in the "Oracle Info" window, except errors, which will appear in the "Oracle
Errors" window. In addition, if an error message is received, the equipment
object will flash.
<P>
To save these filters, so that they automatically restart with tkined, you
must manually enter the information into the tkined.defaults file as above. 
For the above examples we would add the following lines:
<P>
> <SAMP>
> !
> 
> event.filter2.name:	Oracle Info
> 
> event.filter2.host:
> 
> event.filter2.level:	info
> 
> event.filter2.facility:
> 
> event.filter2.process:	oracle
> 
> event.filter2.message:
> 
> event.filter2.action:
> 
> event.filter2.status:	active
> 
> event.filter2.highlight:false
> 
> event.filter2.report:	local
> 
> !
> 
> event.filter3.name:	Oracle Errors
> 
> event.filter3.host:
> 
> event.filter3.level:	error
> 
> event.filter3.facility:
> 
> event.filter3.process:  oracle
> 
> event.filter3.message:
> 
> event.filter3.action:
> 
> event.filter3.status:	active
> 
> event.filter3.highlight:true
> 
> event.filter3.report:	local
> 
> </SAMP>
<P>
**
** TIP ** To use the facility and level fields in event monitoring, you must 
install the replacement syslogd.
**
<P>
To stop the objects from flashing,
<P>
->LMB Click;	"Event" (on menu bar)

->LMB Click:	"Clear All Events" (on pull-down)

<P>
**
** TIP ** The action field can be used to execute any external process if the
	  syslog message appears in that filter group. An obvious example for
	  this is a program that gives an audible warning. The program should 
	  be placed somewhere on the standard search path.
**

* * *

## 
[![Index](icons/index.xbm)](#index)
<A NAME="rstatd">Basic UNIX systems Monitoring (rstatd)</A>

<P>
rstatd is a function (written by Sun, I believe) to provide information on 
CPU Usage, System Load, Disk Activity and Interface Activity. It is broadly 
equivalent to the information from the UNIX functions sa/sar, and is not 
available on some platforms by default. It is certainly available on HP and 
SUN systems, available as a add-on to Linux, not available on SCO. Check on 
your system whether the rstatd function is available. It may be installed but 
not enabled, HP for example does not enable this feature. It is simply a case 
of enabling the feature and rebooting the system to make it available.
<P>
->Select the object of the system you wish to monitor.

->LMB Click:	"IP Monitor"(on menu bar)

->LMB Clock:	"System Load"

<P>
If the error message <SAMP>program not registered</SAMP> is returned, rstatd is not 
enabled on the host you are trying to query.
<P>
If rstatd is enabled, a strip chart will appear, titled "system load" plus a 
value
<P>
repeat the above exercise for

<P>
 The charts will all appear in the same place, so you will need to 
drag them to a suitable place and label them (see above for how to do this).
<P>
System Load is a very useful graph, used in conjunction with CPU usage, it 
gives an indicator as to when the system is being "hammered". The number it 
gives for system usage is defined by a rather complicated algorithm, but what 
is important is the relativity of normal usage to abnormal usage of the system.
The stripchart enables you to easily establish levels of low, normal and 
abnormal usage and to begin looking at ways to flatten out the differences in 
usage levels.

* * *

## 
[![Index](icons/index.xbm)](#index)
<A NAME="fingerd">Monitoring User levels</A>

<P>
In order to monitor the number and name of users actually logged onto the system, you
can make use of the fingerd. **NOTE, fingerd is considered insecure **by many 
systems administrators. Fingerd may also yield unreliable results. If you
wish to use this:
<P>
->Select the host to monitor

->LMB Click:	"IP Monitor" (on menu bar)

->LMB Click:	"Active Users"

<P>
The object will be labelled with the active users.
<P>
**
** BUG? ** You cannot define a monitoring threshold for this job.
<P>
** TIP ** There is a more secure version of fingerd available at 
[ this site](ftp://ftp.bitgate.com/pub/cfingerd).
**

* * *

## 
[![Index](icons/index.xbm)](#index)
<A NAME = "picture">Adding a background Picture</A>

<P>
A network diagram can often be made more understandable by overlaying the 
diagram on a picture, either a map, or a building plan. The picture can be any
size, but it must be an xbm (X bitmap) format or GIF (Graphics Interchange
Format) file.
<P>
Ideas for obtaining background pictures.

<P>
Once you have a background picture available:
<P>
->Select "File" from the menu bar

->Select "Import" from the pulldown menu.

->Select the picture to import into tkined.

<P>
Note that you can move the picture in the workspace but you cannot scale it,
to do that you must use an external graphics package.
<P>
You can add the picture into a group, which allows it to be collapsed. When
expanded, however, the graphic will not hide items beneath it.

* * *

<A NAME="icons">

## Creating and using your own icons
</A>
<P>
You can create and use your own icons in Tkined. The icons need to be 
in xbm format. The icon must be:

<P>
You should save the bitmap into the $TKINED_HOME/bitmaps directory. You should 
also save the same file into the same directory as a mask. e.g if you create an
icon called XYZ.xbm, you should also create a file called XYZMask.xbm
<P>
To add the new icon into the workspace you must modify the tkined.defaults 
file. Each icon used is defined in the tkined.node section, with an entry that
looks like:
<P>
<SAMP>tkined.node1:	pc.xbm	PC</SAMP>
<P>
The first entry is it's position in the icon pull-down menu, the second is
the icon file name and the third is the description on the pull-down menu.
If the description looks like Sun:Sparc Server then this entry will appear
as an item called "Sparc Server" on a cascading menu titled "Sun"
<P>
The simplest way to add an icon to the file is to replace an entry you do not
use, for example you have an entry for an SCO server that you wish to use but
do not need an entry for a hyper cube. Change the entry tkined.node16 from
<P>
<SAMP>hyper.xbm	hyper cube</SAMP>
<P>
to:
<P>
<SAMP>sco.xbm		Sco Unix server</SAMP>
<P>
If you add in an entry to the tkined.defaults file you must ensure that each 
node that follows the new entry is renumbered correctly. If 2 nodes are 
numbered the same then the first entry will be ignored.
<P>
To use the new icon you need to unload and reload tkined.

* * *

## 
[![Index](icons/index.xbm)](#index)
<A NAME="mibs">Loading extra MIBS</A>

<P>
In order for Tkined to query "Enterprise" MIBS, you have to load the MIB table 
into Scotty. First you must obtain the MIB file. The most likely place to find a 
MIB file is on a manufacturers web site. You can alternatively try 
[this ftp site](ftp://venera/isi.edu/mib) where there is a large 
library of MIB files
<P>
Once you have obtained the MIB file, copy the file to $SCOTTY_HOME/mibs
and add the following line to the $SCOTTY_HOME/site/init.tcl file:
<P>
<SAMP>lappend scotty_mibs mibfilename</SAMP>
<P>
Tkined must be unloaded and reloaded to make use of that file. Some MIB files
are dependant on others being loaded first, for example the Intel MIB "ldalert"
assumes that a mib file "common" has already been loaded. If it has not, then
error messages will be generated at tkined startup, and the mib will not be
usable. Ensure that where required, sets of mibs are loaded, and in the correct
order.

* * *

## 
[![Index](icons/index.xbm)](#index)
<A NAME = "print">Printing Graphics from Tkined</A>

<P>
You can print the workspace onto a Postscript printer. Any background picture
is ignored. It is not possible to use any other graphics format, so if 
anybody out there knows of a postscript->PCL converter, let me know...

* * *

## 
[![Index](icons/index.xbm)](#index)
<A NAME = "todo">Getting Started TODO list</A>

<P>
Most of the items that should be in this guide and aren't are
due to the following excuses.

<P>
So the current TODO list looks like this.

<P>
I was going to write a Tkined and Scotty user manual but instead  
I will probably try to write a series of HOWTO style documents to complement 
this guide with more detail in them, which might one day add up to a user 
guide.

* * *

<P>
<ADDRESS>
Getting started with Tkined / Mark Newnham / revised July 96
</ADDRESS>
</BODY>
</HTML>