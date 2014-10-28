This example works only with a Siemes S7 PLC with IP address `192.168.221.102`.

```D
import std.stdio;
import dinodave;

enum DB = 22;
void main(string[] args) {
   enum string IP = "192.168.221.102";

   try {
      auto s7 = new IsoTcp(IP);
      s7.openConnection();
      scope(exit) s7.closeConnection();
      read(s7);

      // write 2 bytes
      ubyte[] buffer = [0x0, 0x01];
      s7.writeBytes(DB, 4, 2, buffer);
 
     read(s7);
   } catch(Exception e) {
      writeln(e);
   }
}

private void read(IPlc s7) {
   // read from address db22.0 6 bytes.
   s7.readBytes(DB, 0, 6);
   writeln("mode db22.0: ", s7.get16);
   writeln("number db22.2: ", s7.get16);
   writeln("trigger db22.4: ", s7.get16);
   writeln();
}
```