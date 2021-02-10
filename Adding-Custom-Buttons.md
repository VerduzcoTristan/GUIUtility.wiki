## Add your own custom buttons
You probably want to make your own functions for when the GUI, that's kind of the whole point right? To create an item with custom functions, you need to use the [Entry](https://github.com/VerduzcoTristan/GUIUtility/blob/main/com/devmclovin/gui/Entry.java) interface

Entry's update once every second, so if you have items that need to change the type, lore, name, or any other value you can do it by changing the value that is returned in the get method. The #onUpdate() method is also run every second if you want to make updating items. _note: items update automatically, the #onUpdate() method is for other code you want to run along side update. So say, changing the item returned in the #getType() method when the player clicks the item will update automatically._

Here is an example of the class in action:

    public class AuthorizeEntry implements Entry {

        private boolean isAuthorized;
    
        public AuthorizeEntry(JavaPlugin plugin) {
            this.isAuthorized = plugin.isThisPlayerAuthorizedToDoWhateverItIsThatIAmCurrentlyTryingToDo();
        }
    
	//Set the material of the item
        @Override
        public Material getType() {
            return this.isAuthorized ? Material.GREEN_WOOL : Material.RED_WOOL;
        }
    
	//The name of the item in the GUI
        @Override
        public String getName() {
            return this.isAuthorized ? "&aAuthorized" : "&cNot Authorized";
        }
    
		//The lore of your item
        @Override
        public List<String> getLore() {
            return null;
        }
    
		//The number of items in the stack
        @Override
        public int getQuantity() {
            return 1;
        }
    
		//The slot in the GUI inventory
        @Override
        public int getSlot() {
            return 13;
        }
    
		//Runs when your item is clicked
        @Override
        public void onClick(InventoryClickEvent event) {

            this.isAuthorized = !this.isAuthorized;

            Player player = (Player) event.getWhoClicked();
    
            String msg;
            if (this.isAuthorized) {
                msg = "Sick bro you're authorized now"
            } else {
                msg = "Awe geez man you aren't authorized now man"
            }
            player.sendMessage(msg);
        }
    
	//Runs once every second
        @Override
        public void onUpdate()
        {
        }
    }

Now that you know all the essential things that make up a well made GUI, its about time to [open it](Opening-your-GUI) now isn't it?