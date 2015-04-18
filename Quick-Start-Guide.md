pyNSrecruit is written in Python 3, so you will need to [install Python 3](https://www.python.org/downloads/windows/) in order to use it.

Once you have installed Python 3 and launched pyNSrecruit, you will be presented with the pyNSrecruit main interface:

![](http://i.imgur.com/4fg8nUb.png)

The first step you need to take is to tell pyNSrecruit which nations to target, known to pyNSrecruit as an *inclusion filter*. pyNSrecruit can target nations based on a list (By Name, to target a specific group of nations), or based on recent happenings (By Action, to target founding, refoundings, etc.), and support is planned for other targets such as through the daily dumps.

First, click the ‘+’ button on the right-hand side of the Filter Targets list:

![](http://i.imgur.com/qk6MGXa.png)

In this example, we will target newly founded nations. Select *Include* in the top dropdown box and *By Action* in the bottom dropdown box, then click *OK*:

![](http://i.imgur.com/71vUvX2.png)

Another window will open to allow you to configure the details of the specific filter. In this case, the only option is whether to target foundings or refoundings. Select *Nation Founding* and click *OK*:

![](http://i.imgur.com/EeG0QLh.png)

Using these settings, pyNSrecruit will attempt to telegram *all* recently founded nations. If you want to narrow down your criteria for telegram recipients, you can make use of *exclusion filters*. If a nation matches one or more exclusion filters, it will not be telegrammed.

Click the ‘+’ button again and select *Exclude* in the top dropdown box and *By Category* in the bottom dropdown box, then click *OK*:

![](http://i.imgur.com/HAqTYDD.png)

The Exclude By Category configuration screen is much larger than that of Include By Action. The filter will match *all* nations which fall into one of the selected categories. If the *Invert filter* option is checked, the filter will match *all* nations which *do not* fall into one of the select categories.

In this example, we will telegram all nations *except* those in the Democratic Socialists or Iron Fist Consumerists categories, i.e. we want to *exclude* nations in these two categories. Check the boxes for *Democratic Socialists* and *Iron Fist Consumerists*, and click *OK*:

![](http://i.imgur.com/GsurGR8.png)

The filters we have added should be visible in the Filter Targets list:

![](http://i.imgur.com/qFM8thK.png)

You can remove a filter by clicking it and pressing the ‘-’ button. You can reorder filters by selecting them and using the ‘^’ and ‘v’ buttons. Editing an existing filter is not currently possible, but is planned for a future release.

In order to actually telegram nations, you will need to [obtain a Client Key and create an API template](http://www.nationstates.net/pages/api.html#telegrams), and input the relevant details into the application.

![](http://i.imgur.com/vojiM6a.png)

The Client Key, shown in the telegram above from the NationStates Moderators, goes in the *Client Key* field.

![](http://i.imgur.com/XeghnRa.png)

The Telegram ID and Secret Key, shown in the message above, go in the *Telegram ID* and *Secret Key* fields, respectively.

![](http://i.imgur.com/t4fnbIK.png)

The *make an API request to URL*, shown in the message above, can also be copied and pasted into the *Get Settings from URL* dialog to automatically extract these details.

![](http://i.imgur.com/fFlMkQ5.png)

![](http://i.imgur.com/KIkDNAN.png)

Depending on your circumstances, you may also wish to change some of the other settings. The sending rate should be changed to match NationStates API requirements based on the content of your telegrams. Activating *Dry Run* will allow pyNSrecruit to compute which nations to send telegrams to, without sending any actual telegrams: this may be useful for testing your filters.

Finally, you will need to save the current settings as a campaign. **Changing settings has no effect unless you save them to a campaign.**

Click the *Save* button at the bottom of the list on the left, give the campaign a name, and click *OK*.

![](http://i.imgur.com/tv6Hg2w.png)

![](http://i.imgur.com/o2TyhqV.png)

Giving a campaign the same name as an existing one will overwrite the original.

Your pyNSrecruit window should now look something like this:

![](http://i.imgur.com/W4zvec1.png)

If you've followed all the instructions, you should be able to click *Start*, and pyNSrecruit will begin telegramming. Messages will appear in the log:

![](http://i.imgur.com/Vhquqhd.png)

You can save and load your campaigns to/from disk using the *File->Save* and *File->Load* commands.