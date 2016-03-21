@startuml

title Classes

  class LinkedListNode<TDataType> {
    Stores data of type <TDataType> and the location of
    the next and previous LinkedListNodes.
  }
  class ListIterator<TDataType> {
    Allows the retrieval and traversal of list elements
    of type <TDataType>.
  }
  class List<TDataType> {
    Container class that can store <TDataType>.
    ..
    Must satisfy behavior of a container class:
    1) Add/Insert
    2) Remove/Delete
    3) Search
    4) Sort
    5) Iterate
  }
  class Stack<TDataType> {
    Container class that can store <TDataType>.
    Restricted to first-in last-out behavior.
    ..
    Will use inheritance from List to achieve following behavior:
    1) Peek
    2) Pop
    3) Push
  }
  class Queue<TDataType> {
    Container class that can store <TDataType>.
    Restricted to first-in first-out behavior.
    ..
    Will use inheritance from List to achive following behavior:
    1) Peek
    2) Enqueue
    3) Dequeue
  }
  class InfixExpressionEvaluator {
    Must satisfy following behavior:
    1) Set Expression
    2) Display Expression
    3) Evaluate Expression
    4) Get Evaluated Result
  }
  class Operand {
    Description: An operand may be a constant or a variable
    ==
    -String symbol
    -double * value
    +String getSymbol()
    +double getValue()
    +void setValue(String symbol)
  }
  abstract class AbstractOperator {
    Description: For this assignment, an operator may be 
    unary or binary
    ==
    -const int maxNumberOfOperands
    +{abstract} Numeric Evaluate(List<Operand> operands)
  }
  class UnaryOperator {
    Description: Evaluate will only accept a single operand
    ==
    +Numeric Evaluate(List<Operand> operands)
  }
  class BinaryOperator {
    Description: Evaluate will only accept two operands
    ==
    +Numeric Evaluate(List<Operand> operands)
  }
  class Token {
    A token is a symbol representing
    an operand or an operator
    ==
    
  }
  class Tokenizer {
    A tokenizer breaks down an expression into
    its individual tokens
  }
  class InfixParser {
    The infix parser will take an infix expression
    and generate a postfix expression
  }
  
  List "1" *-up- "many" LinkedListNode: Composition
  Stack "1" *-up- "1" List: Composition
  Queue "1" *-up- "1" List: Composition
  ListIterator "1" *-up- "1" LinkedListNode: Composition
  
  InfixParser "1" *-up- "1" Stack: Composition
  InfixParser "1" *-up- "1" Queue: Composition
  
  Token "1" *-down- "1" Operand: Composition
  Token "1" *-down- "1" AbstractOperator: Composition
  
  Tokenizer "1" *-down- "many" Token: Composition
  
  AbstractOperator <|-down- UnaryOperator: Inheritance
  AbstractOperator <|-down- BinaryOperator: Inheritance
  
  InfixExpressionEvaluator "1" *-up- "1" InfixParser: Composition
  InfixExpressionEvaluator "1" *-down- "1" Tokenizer: Composition

@enduml