# Solution1

TR
* Soru 9 da bizden istenilen görev girilen 3 basamaklı bir sayının küpleri toplamı sayının kendisine eşit olup olmadığını bulan projeyi yapmak. <br>
* Bu sorunun çözümü için aşağıdaki kod bloğunu kullanarak yapacağız.Kullanıcı bir sayı girişi yapacak. Bu C# kod bloğu, kullanıcıdan bir sayı girmesini bekler ve girilen sayının üç basamaklı bir tamsayı olup olmadığını kontrol eder. Eğer girdi üç basamaklı bir tamsayı ise, her bir rakamın küpünü toplar ve bu toplamın giriş sayısına eşit olup olmadığını kontrol eder. Sonuca göre ekrana "Yes" veya "No" mesajını yazdırır.





EN
* The task requested from us in Question 9 is to make a project that finds whether the sum of the cubes of a 3-digit number entered is equal to the number itself.<br>
* To solve this problem, we will use the code block below. The user will enter a number. This C# code block expects the user to enter a number and checks if the entered number is a three-digit integer. If the input is a three-digit integer, it adds the cube of each digit and checks whether this sum equals the input number. Depending on the result, it prints the message "Yes" or "No" on the screen.


```
Console.WriteLine("Please enter a number whose cubed sum is equal to itself: ");
string userLogin = Console.ReadLine();

//Kullanıcı girdisi double türüne dönüştürülebilir mi ve üç basamaklı mı kontrol edilir.
if (double.TryParse(userLogin, out double number) && userLogin.Length == 3)
{
    //Rakamlarının küpleri toplamı hesaplanır.
    double cubeSum = userLogin.Sum(number => Math.Pow(Convert.ToDouble(number.ToString()), 3));

    //Eğer sayı rakamlarının küpü toplamına eşitse "Yes", aksi halde "No" mesajı yazdırılır.
    Console.WriteLine(cubeSum == number ? $"Yes,  {number} The number is equal to the sum of the cube of its digits."
                                           :
                                           $"No, {number} The number is not equal to the sum of the cube of its digits.");
}
else
    Console.WriteLine("Please enter a 3-digit number.");

```


![Screenshot_124](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/a489a76c-faed-44b2-9b47-992cded25c0b)

![Screenshot_125](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/d492aa1d-85be-4261-b545-f9bb7c5926bf)
