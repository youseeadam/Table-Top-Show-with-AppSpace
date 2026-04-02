# How I build a Table Top Demo Environment
This project allows a person to easily show the Logitech portfolio and customize it for events without requiring a lot of hardware.  The idea behind this is that the Display is mirrored to the Tap using DisplayLink Manager which allows you to select objects, as though the display people are looking at is a touch screen.. The Creative console allows you to control cards in a channel, take you back to the main screen, Move between virtual desktops and change display inputs.

Using virtual desktops allows you to have the AppSpace on one virtual desktop, Sync demo on another, and a camera or meeting on another.  You can add as many desktops as you want.  Though having more than three complicates the navigation

# Hardware Requirements:
Windows Compute: Nuc for example, but can be any PC.
You can use any PC you want, a Laptop will work, or a Nuc.  It needs to be running Windows 11.  Before you leave for the event, disable Windows Updates.

## Tap Cate5e
The Tap should be plugged into the same port on the compute every time.  A USB hub is okay to use for this, as long as everything is always plugged into the same port.

## Creative Console
You only need the buttons.  The dials are too sensitive, even throttled down, to navigate around pages, plus it is another device that you don't really need.  Streamdeck is also an option for this too.  The streemdeck offers more buttons so having to change between pages isn't needed.  But the setup for this, 9 buttons is enough.

# Software Setup:
Virtual Desktops
A virtual desktop makes it very easy to show multiple resources on a single display without clutter. Switching between virtual desktops is not the most pretty of events, but there is no way even using third party tools to call a desktop by an index or name when using the creative console.

I use three virtual desktops

* AppSpace
* Sync
* The Camera App. This means you also need a camera
* DisplayLink and DisplayLink Manager
You need both of these tools to make this work.  Display Link Administrator is a separate download.: Windows Driver Downloads for Downloads Section | Synaptics.

1. Install both DispLink and DisplayLink Manager
2. At this point your tap needs to be connected.
3. Open the DIsplayLink Manager
4. You will see a list of all displays, select Flare (don't worry about the resolution, it will get fixed next)
<img width="200" height="499" alt="image" src="https://github.com/user-attachments/assets/28755962-21a7-4573-82af-9a0efaf2bc26" />

5. Set the Resolution to 3840x2100 (or whatever your display is set to)
6. Set the option to Duplicate with 1
<img width="200" height="1349" alt="image" src="https://github.com/user-attachments/assets/8cabfba0-b34d-4651-a5a8-0d4a693d1609" />

# Options + (to configure the Creative Console)
There are at minimum 5 buttons that need to be configured. The problem is that if you are on the AppSpace desktop, you need to press Next Virtual Desktop twice.  I also use Icons instead of words to make it easy to figure out what to press quickly.

| Action | Creative Console Type | Command |
| ------ | --------------------- | ------- |
| Next Slide | Keyboard→Keyboard Shortcut | Right Arrow |
| Previous Slide | Keyboard→Keyboard Shortcut | Left Arrow |
| AppSpace Menu | Keyboard→Keyboard Shortcut | Escape |
| Next Desktop | Navigation→Desktop→Next Desktop | Previous Desktop |

You can download a sample of this setup (with the Sony Bravia command from here.

- A note about the Creative Console and cmd.exe and PowerShell.exe.  While there is a Run command (open → Advanced → Run), this will always bring a dialog box.  There is no way to hide this action from happening.  If Options + had a built in PowerShell and and cmd.exe that ran hidden, with an option to run with highest privileges, that would work.  It's also important to know that because of how Options + runs, you cannot import PowerShell modules within a script.  You would need to have a script to call another script under elevated permissions, which doesn't always work.

- A note about Easy Switch: Options + has a great feature called Easy Switch.  It allows you to switch keyboards and mice to a different PC.  However, using the creative console, it only works one direction.  For example, if the CC is connected to the Nuc, and that is device 1 on the keyboard and mouse, when you use a easy switch to a second device, for example a logi dock flex, that will work, however, you cannot switch back to the Nuc with CC since it is not connected to the Flex. It dopesn't matter if you are using a bolt receiver or bluetooth.

# Optional:  
Sony Bravia.  The Sony Bravia has on board APIs that allow you to easily switch input sources from the Creative Console.
Most Sony displays have three inputs, here is how you can use all three

The PC
A room System
Logi Dock Flex
While this is more hardware, it allows you to talk about all three of these with a single display, which is the majority of your desk real estate.

As APIs continue to be developed, I will add those, for example LG and Samsung.

## Configuring the Sony Bravia
1. Go to Settings
2. Go to Network Settings
3. Go to IP Control
4. Under Authentication enable Pre-Shared Key
5. Enter a key, the scripts I provide use 1234

## Adding the Sony Bravia to Options+
1. Download the following script and place it in c:\scripts
2. Add a Run command with the following command: PowerShell.exe || -windowstyle hidden  -executionpolicy bypass -file  c:\scripts\Set-InputHDMI.ps1 2
3. Change the 2 at the end for each HDMI input using, for example 1 2 3
- This will cause a windows command prompt to show quickly on the window, but the display will switch quick enough.

## WiFi Portable Gateway.
These are a must for small trade shows, where you may have only one ethernet, or have to use a guest wifi that requires a login.  I personally like the GL.Net Slate series.  There is some configuration you should do on these before use

- Lower the signal strength to minimum.  The higher the strength, the more devices it discovers and will affect performance of the device.
Not all your devices need ethernet, a room system will, and a Logi Dock Flex, most everything else can work off wifi well.  Or bring a hub (but that is yet more equipment to deal with).  If you want to show a scheduler, make sure the Hub has PoE+ on it (the GL.Net does not).

# AppSpace:
Cards for what you want to show.  I created a template that uses the Logitech Green as the background.
In the Tradeshows Instance there is a card called Logitech Green. It uses the green standard background color.  It is based off the Announcement Template.  It includes the Logitech Logo as well. This is the most flexible card type.

The Windows PC added to AppSpace as a device.
1. From AppSpace go to system→Downloads→Download the Appspace App for Universal Windows Platform (UWP WebView2). 
2. This will download a AppPackages.zip file
3. Open a PowerShell command as admin.
4. Set the execution policy to unrestricted: set-executionpolicy unrestricted
5. Run Install.ps1
6. Click to Run at each security warning
7. A second powershell window will open and run at the security prompt
8. The setting window will open
9. Scroll down to the for Developers section. If you don't see this setting, when you run it a second time, it will show up.
10. Enable Developer mode
11. Minimize it, don't quit it
12.Continue to Run through all the security warnings
13. After the script finishes, run the script a second time
14. Restart the compute
15. Launch the appspace app, that will show in the start menu.  If you don't see it, run the install.ps1 one more time.
### Device configuration in AppSpace
1. Set the device to Users browse published channels
<img width="200" height="313" alt="image" src="https://github.com/user-attachments/assets/a0619105-aba7-4a08-9ea6-f754b4dd6ac1" />

Then go to device Properties and add the following properties. You can find more about these at the following URL:Configure Appspace App (2.0) Channel Browsing Theme via Device Property --> Community. 

| Setting | Value |
| ------- | ----- |
| Customize background scroll behaviour | FALSE |
| play.cache | all |
| player.cursor.visibility | hidden |
| player.play.themesettings.channel.fullscreen.back | TRUE |
| player.play.themesettings.channel.fullscreen.back.placement | bottomright |
| player.play.themesettings.home.background.scroll | none |
| player.play.themesettings.home.channelcolumns.count | 6 |
| player.play.themesettings.home.channelrows.count | 2 |
| player.play.themesettings.home.clock.enable | FALSE
| player.play.themesettings.home.livechannels.sortby | name |
| player.play.themesettings.home.logo.enable | FALSE |
| player.play.themesettings.home.search.enable | FALSE |
| player.play.themesettings.home.sidebar.enable | FALSE |
| Set content to play entire playlist once, before returning to main menu | goback |

## Building Channels
Build your channels the way you need.  I build mine into two categories: a Story, for example Introduction to Logitech.  The second is Devices, so each channel is dedicated to a single device.  This is broken down into at least three slides: and introduction, which I would simply title the product name, then the experience which is the product name experience, and there maybe more than one, then last is is what's in it for IT, this would be called product name for IT.  This way it is also tracked in alphabetical order.  Though this is not important on how channel groups work, but keeps everything titled the same.

### Settings required
- Ensure that the name is short and clear.  A good name is Rally Bars, a bad name is All About Logitech Rally Bars.  As you build the name remember that this is the order in which they will show in the group.  So Rally Bars will come after Rally AI Camera
Set the time for each channel to be longer than you think.  I have mine set for 15 minutes. Setting the high time length will allow me to control the time I spend on each slide and use the Creative Console to navigate to the next slide.
In the upper right corner, click on the settings
<img width="200" height="219" alt="image" src="https://github.com/user-attachments/assets/616ce07e-5d84-4246-be37-0feb23509d68" />
- Set the time duration
<img width="200" height="587" alt="image" src="https://github.com/user-attachments/assets/c791280e-4172-4ea7-9198-ede9d248d072" />

- In the settings section, in the overview, click the edit to show an Icon.  This icon is what is used in the channel group for that channel.  The image should be in 16x9, even though the thumbnail is not. It does not need to be a high resolution image.  If your image is transparent, the image background will show up white.
- IMPORTANT: If you are going to use a background image, and not just a color, you need to ensure that the icons used here work well with the color pallet of your background image.  So if you have a light colored icon, and a light colored background image, it will not be easy to see the icon on the background image.

### Building Channel Groups
A channel group is the heart of this entire setup.  Think of a group of common stories or products.  I try to use terminology based off existing marketing materials. Here are some examples of channel groups:

### Personal Workspaces
Spaces
Accessories
About Logitech
Room Control
The Way We Enable
- IMPORTANT: The size of each tile in a group is based off the Column Count setting, the larger that is, the smaller the icons are.  I have found 6 to be a good size
- IMPORTANT: As of the writing of this article, the row count does not work.  This means that each group can only have as many channels as columns, otherwise you start scrolling left and right, and not just up and down.

To create a channel group
1. Go to Channels
2. Create a new Channel Group
   <img width="200" height="354" alt="image" src="https://github.com/user-attachments/assets/06e46188-ef78-463b-813a-a068a3b209b1" />

4. Give the group a name. This is important, the order in which the groups appear is by alphabetical order.
5. In the Edit tab, add all your channels.  Regardless of the order listed in this view, they will be listed in alphabetical order in the group on the display.
6. Go the settings and add a an Icon.  This is not actually used in the channel group, but makes it easier to quickly identify your groups.
7. Go to the publish tab and add your device to the channel group
8. Using a custom background
9. You can use a color background or an image, or a channel of images.

### To use an image as your background
1. Create a channel called (it must be this specific name, case sensitive): Interactive-Theme-Background
2. Add to that channel Media (you can do a card, but it doesn't work as well).  The media should be 16x9, and in a high quality.
3. When choosing media find ones that are the same color pallet.  As an example, using an image that is dark followed by light can make it hard to see images.
- IMPORTANT: If you are going to use a background image, and not just a color, you need to ensure that the icons used here work well with the color pallet of your background image.  So if you have a light colored icon, and a light colored background image, it will not be easy to see the icon on the background image.

Once you have added your images, choose a duration time for each image to cycle through.  You don't want it to be too fast otherwise it is distracting.  I found that 2 minutes is a good cycle time.
In the upper right corner, click on the slide time.  
<img width="200" height="293" alt="image" src="https://github.com/user-attachments/assets/2c6adc06-660a-4d80-967f-9b53c2cdf815" />  

Set the Default Contact Duration Time.  
<img width="200" height="628" alt="image" src="https://github.com/user-attachments/assets/eb922655-d58f-46ad-8cc1-dc877b9eae59" />  

Add that channel to ANY channel that is part of the group.  Do not add it this channel directly to the group, otherwise it will just show up as a group in the guide, it MUST be added to ANY group that is part of the channel group.
Using a background color
Ensure that there is no channel called Interactive-Theme-Background added to any channel that is part of the group
In the device properties add the following option: player.play.themesettings.home.background.color with the HEX or RGBa color.
Changes

If you make changes to the card, channel or group, it is important to re-sync the device.
