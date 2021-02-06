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
    }

That's all for this guide! For the next steps head on over to [Creating Your First GUI](Creating-your-first-GUI)
