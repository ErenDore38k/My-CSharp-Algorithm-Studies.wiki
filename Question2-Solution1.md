
TR
* İkinci soruda bizden istenilen görev kullanıcının girdiği iki sayının karelerinin toplamını bulmak.<br>
* İkinci çözüm olarak aşağıdaki kod bloğunu kullanarak yapacağız. Bu çözüm kullanıcı önce birinci sonra ikinci sayıyı girecek sonra girilen sayıların kareleri toplamı ekrana yazdıracağız.<br>
* Bir sayının kareleri toplamını bulmak için sayıyı kendisiyle çarparız. Örn 6*6 = 36


EN
* In the second question, the task requested from us is to find the sum of the squares of the two numbers entered by the user.<br>
* As the second solution, we will do it using the code block below. In this solution, the user will first enter the first and then the second number, and then the sum of the squares of the entered numbers will be printed on the screen.<br>
* To find the sum of squares of a number, we multiply the number by itself.




Console.WriteLine("Please enter the first number.");<br>
int number1 = Convert.ToInt32(Console.ReadLine());<br>
number1 = number1 * number1;

Console.WriteLine("Please enter the second number.");<br>
int number2 = Convert.ToInt32(Console.ReadLine());<br>
number2 = number2 * number2;

Console.WriteLine(number1 + number2);




![Screenshot_94](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/7968946a-d58f-4e24-b33b-caa4789ee02b)


