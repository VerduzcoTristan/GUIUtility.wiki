## Installation
You can copy the classes directly into your project (4.4KB).

## Getting Started
To begin, store an instance of the [GUIManager](https://github.com/VerduzcoTristan/GUIUtility/blob/main/com/devmclovin/gui/GUIManager.java) class in your main class. You are going to use this class for opening inventories. It also stores and tracks all active GUI instances.

I recommend setting up your main class something like this:

    public class MainClass extends JavaPlugin {

        private GUIManager gui;
    
        @Override
        public void onEnable() {
            this.gui = new GUIManager(this);
        }

        public GUIManager getGUI() {
            return this.gui
        }


## Creating your first GUI
The GUI class is the template for all GUI's. It holds all your buttons, open and close functions, and more.

Here is an example of the class in use:

    public class BlockGUI implements GUI {

        private Inventory inventory;
    
        private List<Entry> entries;

		//The unique identifier for your gui
        @Override
        public String getIdentifier()
        {
            return "blockmenu";
        }
    
		//List of a GUI's inventory entries
		//We will cover this later on
        @Override
        public List<Entry> getEntries()
        {
            return this.entries;
        }
    
        @Override
        public Inventory getInventory()
        {
            return this.inventory;
        }
    
        @Override
        public void setInventory(Inventory inventory)
        {
            this.inventory = inventory;
        }
    
		//This is the size of your GUI menu
		//Value must be a factor of 9
        @Override
        public int getSize()
        {
            return 27;
        }
    
		//The title that will display at the top of the GUI
        @Override
        public String getTitle()
        {
            return "&cBlock Menu";
        }
    
		//This will run when your inventory is opened
        @Override
        public void onOpen()
        {
        }
    
		//This will run when your inventory is closed
        @Override
        public void onClose()
        {
        }
    }

That's all for this guide! For the next steps head on over to [Creating Your First GUI](Creating-your-first-GUI)
