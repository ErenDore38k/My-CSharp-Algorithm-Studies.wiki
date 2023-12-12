

TR
* 1.Soruda bizden istenilen görev iki sayının toplamını veren projeyi yapmak.<br>
* Birinci çözüm olarak aşağıdaki kod bloğunu kullanarak yapacağız. Bu çözüm iki int değişken ile sayıları atayıp sonra toplama yaptırmak olacak.


EN
* The task requested from us in question 1 is to make a project that gives the sum of two numbers.<br>
* As the first solution, we will do it using the code block below. This solution will be to assign numbers with two int variables and then add them.

 int number1 = 200;<br>
int number2 = 58;<br>
Console.WriteLine(number1 + number2); 



![Screenshot_90](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/46652c11-f4c5-4358-a7a6-dc0ebe211c83)




# Question1 Solution2
TR
* 1.Soruda bizden istenilen görev iki sayının toplamını veren projeyi yapmak.<br>
* Birinci sorunun ikinci çözümünde aşağıdaki kod bloğunu kullanarak yapacağız. Bu çözümde ilk olarak değişkenleri tanımladık sonra değer ataması yaptık sonra toplama işlemini yapıp ekrana yazdırdık.

EN
* The task requested from us in question 1 is to make a project that gives the sum of two numbers.<br>
* We will do the second solution to the first problem using the code block below. In this solution, we first defined the variables, then assigned the values, then performed the addition and printed it on the screen.

int number1, number2, total;<br>
number1 = 269;<br>
number2 = 777;<br>
total = number1 + number2;<br>
Console.WriteLine(total);


![Screenshot_91](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/0ea05d30-f4bb-47cd-b7c9-0358f85fa6c2)


## Question1 Solution3
TR
* 1.Soruda bizden istenilen görev iki sayının toplamını veren projeyi yapmak.<br>
* Birinci sorunun üçüncü çözümünde kullanıcıdan önce birinci sayıyı girmesini sonra da ikinci sayıyı girmesini istedik. Sonra da bu iki sayıyı toplayıp ekrana yazdırdık.<br>
* Bu üçüncü çözümün getirdiği esneklik şudur: Kullanıcı bu çözüm sayesinde kafasına göre random bir şekilde rakamları kendisi belirleyebilir.


EN
* The task requested from us in question 1 is to make a project that gives the sum of two numbers.<br>
* In the third solution to the first problem, we asked the user to enter the first number and then the second number. Then we added these two numbers and printed them on the screen.<br>
* The flexibility brought by this third solution is this: Thanks to this solution, the user can determine the numbers randomly according to his/her mind.

Console.WriteLine("Please enter the first number.");<br>
int number1 = Convert.ToInt32(Console.ReadLine());

Console.WriteLine("Please enter the second number.");<br>
int number2  = Convert.ToInt32(Console.ReadLine());

Console.WriteLine(number1 + number2);



![Screenshot_92](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/dd51e530-5747-4d5e-936f-17c47d70f47c)


### Question1 Solution4
TR
* 1.Soruda bizden istenilen görev iki sayının toplamını veren projeyi yapmak.<br>
* Bu dördüncü çözümde kod bloğunu sonsuz döngü yaptık ve try -catch blokları ile kullanıcının doğru bir giriş yapıp yapmadığını kontrol ederek en son yine toplamı ekrana yazdırdık.


EN
* The task requested from us in question 1 is to make a project that gives the sum of two numbers.<br>
* In this fourth solution, we looped the code block infinitely and used try-catch blocks to check whether the user entered correctly and finally printed the total on the screen.


while (true)<br>
{<br>
    try<br>
    {<br>
        Console.WriteLine("Enter the first number.");<br>
        int number1 = Convert.ToInt32(Console.ReadLine());<br>
        Console.WriteLine("Enter the second number.");<br>
        int number2 = Convert.ToInt32(Console.ReadLine());<br>
        Console.WriteLine(number1 + number2);<br>
        break;<br>
    }<br>
    catch<br>
    {<br>
        Console.WriteLine("Please enter an appropriate value.\r\n");<br>
    }<br>

}<br>
Console.WriteLine("while over");<br>



![Screenshot_93](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/13a3fa46-3b13-4aaf-9ea9-0a45b150188c)




