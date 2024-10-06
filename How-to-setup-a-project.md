## Requirements
 - Visual Studio
 - An internet connection

# Guide

## Step 1
Create a new project in Visual Studio.
When you first open Visual Studio, you will be greeted with a page to select an existing project, or start a new one.
![image](https://github.com/user-attachments/assets/a3f78541-82da-4a43-9d4d-2da27d1ce8db)

Start a new project, and you will have to select a project type. If you want your client to have a GUI (Graphics user interface), choose Windows Forms App. If you just want a CLI (Command Line Interface), then choose Console App. Be careful not to select the type that says ".NET Framework" as this is an older project type and may have compatibility issues.
![image](https://github.com/user-attachments/assets/a366b27e-f4b0-45c9-8417-55364de6b282)

## Step 2 (Forms Application)
If you want to create a custom form, you can add buttons and textboxes etc to the Form1 that is created in the project by default, and your code will be in Form1.cs.
If you want to make use of the Archipelago.Core.GUI package, which includes a premade form, you can delete Form1.cs and your code will be in Program.cs.

## Step 3
Adding the NuGet packages for the Memory Address Libraries.
Right click on your project in the Solution Explorer (by default, this will be a panel on the right of the screen) and select Manage NuGet Packages
![image](https://github.com/user-attachments/assets/ab4bdcf2-e402-4dff-9a56-a30e6058d1e2)  
in the new page that opens, navigate to the Browse tab, and search for ArsonAssassin, or Archipelago. this should find the libraries.
Select Archipelago.Core and install it to your project. If you are using the prebuilt GUI, you will also need to install Archipelago.Core.GUI separately.
You can also select an emulator package if relevant, such as Archipelago.ePSXe. This is not mandatory, as you can instead implement your own GameClient (explained later)
![image](https://github.com/user-attachments/assets/b45c6cf4-bc44-497b-904e-8f3bcc5ffb26)

## Step 4
You can skip to step 7 if you are not using the GUI package.
Go to the Program.cs file, and update the Program class as follows:
At the top of the class, after this line
```
 internal static class Program 
{
```
you should add the following lines
```
public static ArchipelagoClient Client {get; set;}
public static MainForm MainForm {get;set;}
```
These will be the objects you reference when you make use of the libraries.
next, we need to initialize them with a value.
in the Main() function, we will change the line that says
```
Application.Run(new Form1());
```
and replace it with
```
MainForm = new MainForm();
Application.Run(MainForm);
```
This tells the program to start up the prebuilt UI when the application runs.

## Step 5 (optional)
This step can be skipped if you don't want to customise the prebuilt UI, or plan to make your own.
If you want to customise the prebuilt UI, you can create an instance of GuiDesignOptions, and set the properties you want to change, such as text color, title, button color, etc.
```
var options = new GuiDesignOptions
{
  BackgroundColor = Color.Purple,
  ButtonColor = Color.Green,
  ButtonTextColor = Color.Cyan,
  TextColor = Color.Red,
  Title = "This is my form title",
  Image = Image.FromFile("MyImage.png");
}
```
And you can pass this in to the MainForm we created earlier, like so
```
MainForm = new MainForm(options);
```

## Step 6
If you are using the premade GUI, you can now register to the ConnectClicked event, which will run your code when the user clicks the connect button. This event will tell you what the user has entered for the Host, Slot and Password.
```
MainForm.ConnectClicked += MyFunction;
```
This line should be after you create the MainForm, but before calling Application.Run(MainForm).
Outside of the Main() function, you now need to add a new function, with the name you used before (i.e. MyFunction)
```
public static void MyFunction(object? sender, ConnectClickedEventArgs e)
{
}
```
In this function, you can handle connecting to archipelago, the game you are running, and do all the other setup required.

## Step 7
We must first connect to a game. If you are using one of the emulator packages, this can be done like the following example
```
ePSXeClient gameClient = new ePSXeClient();
var connected = gameClient.Connect();
if(!connected)
{
  MainForm.WriteLine("Could not connect to ePSXe process");
  return;
}
```

## Step 8
Next, we must connect to Archipelago, and log our user in.
```
Client = new ArchipelagoClient(gameClient);
Client.Connect(e.Host, "My Game Name");
Client.Login(e.Slot, !string.IsNullOrWhiteSpace(e.Password) ? e.Password : null);
```
You may notice the slightly longer way of passing in the password. This allows us to handle situations where no password is used.

At this point, you can make use of the Memory functions, and if you so choose, can implement your own logic for sending locations, receiving items, and completing the goal. Otherwise, you can make use of the built in functionality by completing the following steps.

## Step 9
After the client has logged in, you can pass a List<Location> to Client.PopulateLocations();
This will automatically send a location check when a given memory address value matches a criteria.
a location has the following properties.
```
    public ulong Address { get; set; }
    public int AddressBit { get; set; }
    public string Name { get; set; }
    public int Id { get; set; }
    public LocationCheckType CheckType { get; set; }
    public string CheckValue { get; set; }
    public LocationCheckCompareType CompareType { get; set; }
```
 - Address: This is the Memory Address that you want to monitor for this location
 - AddressBit: In the case of a binary value, this tells the client which bit of memory is the correct flag for this check.
 - Name: The name of the location
 - Id: The Archipelago Id of the location
 - CheckType: This tells the client which Data Type is being checked. Currently supports Bit, Int, UInt, Byte
 - CheckValue: If not using a Bit type, this allows you to specify the value to compare against
 - CompareType: This allows you to determine the type of comparison used. Options are Match (default, requires an exact match), GreaterThan, LessThan

## Step 10
To receive items from the client, you can register to Client.ItemReceived. This event will provide a model containing the item id, and the location id that it came from. You can then write the code your implementation uses to give this item to the player. for example:
```
Client.ItemReceived += Client_ItemReceived;

private static void Client_ItemReceived(object? sender, ItemReceivedEventArgs e)
{
   var itemId = e.Item.Id;
   var itemToReceive = AllItems.First(x => x.Id == itemId);
   if (itemToReceive != null)
   {
       AddItem((int)itemToReceive.Category, itemToReceive.Id, 1);
   }
}
```