Welcome to the RedisSample wiki!

Start Visual Studio and Create a web api Solution



```
 public int? Getresult()
 {
     switch (Operand)
     {
         case OperandEnum.add:
             return Add();
         case OperandEnum.minus:
             return Minus();
         case OperandEnum.divide:
             return Divide();
         case OperandEnum.multiply:
             return Multiply();
         default:
             return null;

     }
     
 }
```