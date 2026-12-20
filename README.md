# c-mini-ATM-system-
used of program c#
using System;
class Program
{

static void Main ()  
{  
    Console.WriteLine("mini ATM system");  
    Console.WriteLine("ATM pin");  
    int pin = int.Parse(Console.ReadLine());  
    Console.WriteLine("1.check balance");  
    Console.WriteLine("2. deposit");  
    Console.WriteLine("3. withdrawal");  
    Console.WriteLine("enter choice");  
    int choice= int.Parse(Console.ReadLine());  
      
    switch (choice)  
    {  
        case 1:  
        Console.WriteLine("2000 avilable balance");  
          
        break;  
          
            case 2:  
            Console.WriteLine("deposit balance");  
              
            break;  
              
                case 3:  
                Console.WriteLine("withdrawal balance");  
                  
                break;  
                default:  
                  
                  
                  
                    Console.WriteLine("wrong");  
                      
                      
                    break;  
                    }  
                          
                     
                      
         Console.ReadLine();  
         }  
      }  
                      
                  
                  
      
Ye code ki zip file banka de