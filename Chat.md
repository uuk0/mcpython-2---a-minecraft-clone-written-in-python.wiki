the chat is used to store informations about the chat.
Command Parser is callen from here

class chat(Inventory):
  draw(): draws the chat
  on_key_press(symbol, modifiers): callen by the eventhandler
  execute(command): execute an command
  printLine(line): print a line to the chat

G.chat is the object of the class chat