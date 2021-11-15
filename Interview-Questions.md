1) Write a program for either of these mentioned below:

  a) Write a programming logic for fibonnassi series.
  expected output: 1, 1, 2, 3, 5, 8, 13 etc.
  ==================================================
  <?php

  function printFibonacci($n)
  {
   
    $first = 0;
    $second = 1;
   
    echo "Fibonacci Series \n";
   
    echo $first.' '.$second.' ';
   
    for($i = 2; $i < $n; $i++){
   
      $third = $first + $second;
   
      echo $third.' ';
   
      $first = $second;
      $second = $third;
   
    }
  }
    
  /* Function call to print Fibonacci series upto 6 numbers. */
   
  printFibonacci(6);

  ?>
  ==================================================
  OR 

  b) Write a programming logic for Prime number between 1 to 100.
  expected output: 2, 3, 5, 7, 11, 13, 17, 19 and etc
  =====================================================
  function primeno($n){

    for($i=1;$i<=$n;$i++){  //numbers to be checked as prime

            $counter = 0; 
            for($j=1;$j<=$i;$j++){ //all divisible factors


                  if($i % $j==0){ 

                        $counter++;
                  }
            }

          //prime requires 2 rules ( divisible by 1 and divisible by itself)
          if($counter==2){

                 print $i." is Prime <br/>";
          }
      }
  } 

  primeno(100);  //find prime numbers from 1-100
  =====================================================

2) Write the output for each questions mentioned below:

  a) What would be output for below code, answer for each line :
  <?php 
    echo '<br>'.$x = 10;
      10
    echo '<br>'.$x+++$x;
      11
    echo '<br>'.$x;
      11
    echo '<br>'.$x = $x+++$x;
      23
  ?>

  b) What would be output for below code in each line:
    <?php 
      for($i=10; $i <= 15; $i++);
        echo '<br>'.$i; 
          16
    ?>

  c) What would be the output of below code:    
    <?php echo "stage 1";?>
      stage 1
    <? echo "stage 2"; ?>
    <?= "<br>stage 3"; ?>
      stage 3

  d) What would be the output of below code: 
  <?php 
    $test = "hello world"; 
    $a = "test"; 
    echo $$a;
      hello world 
    echo "$a";
      test
    echo '$a';
      $a
  ?>  


------------------------------

Laravel Interview Questions:

1. Current version of laravel: 8.0

2. Stable version of laravel: 7.0

3. What is bundles in laravel? 
  In Laravel, bundles are called packages. You could also use a custom package to easily split your application into module. 

4. What is Traits in laravel? 
  A Trait is simply a group of methods that you want include within another class. 
  A Trait, like an abstract class, cannot be instantiated on it’s own.

5. List any 3 packages of laravel?
  envoy,passport,socialite, cashier,scout

6. Which package used for social login? 
  socialite

7. How to enable query log in laravel?
  enablequerylog()

8. How can we pass one dynamic value to all view pages of whole project?
  add to the "AppServiceProvider" or generate a "separate service provider"
  ViewComposer
  https://laravel.com/docs/5.3/views#sharing-data-with-all-views

9. What is Microservices laravel?
  «Microservices» or «microservice architectural style» is an approach to developing a single application as a suite of small parts – services accessed through APIs - as opposed to «monolithic architectural style» when an application is built as a single unit.

10. What is Lumen API?
  Lumen is a micro-framework built on top of Laravel's core components. Lumen utilizes a lot of familiar concepts from Laravel such as Eloquent, caching, routing, middleware and it's service container.

11. What is Middleware?
  - Middleware acts as a bridge between a request and a response.
  - Laravel includes a middleware that verifies whether the user of the application is authenticated or not.

12. What is ActiveRecord implementation in laravel?
  Laravel implements Active Records by Eloquent ORM.

13. What is eloquent model?
  Models are mostly used to interact with the database using Eloquent ORM. Eloquent provides simple ActiveRecord implementations for database interaction.

14. What is CSRF token?
  Prevent a Cross-Site Request Forgery with a CSRF token.
  To protect your application, Laravel uses CSRF tokens. CSRF tokens are strings that are automatically generated and can be attached to a form when the form is created

15. How to disable CSRF Token in Laravel?
  You can Disable CSRF on few routes by editing. 
  app/Http/Middleware/VerifyCsrfToken.php,
  protected $except = [
        //
    ];

16. List types of relationships available in Laravel Eloquent?
  One To One - hasOne
  One To Many - hasMany
  One To Many(Inverse) - belongsTo
  Many To Many - belongsToMany
  Has Many Through - hasManyThrough
  Polymorphic Relations
  Many To Many Polymorphic Relations

17. Which Template Engine used by Laravel?
  Blade is the simple, yet powerful templating engine provided with Laravel.

18. How to get Logged in user info in Laravel?
  use Illuminate\Support\Facades\Auth;

  $user = Auth::user();
  print_r($user);

19. How to use custom table in Laravel Model?
  class Article extends Eloquent {
      protected $table="custom_table_name";
  } 

20. What is Lazy vs Eager Loading in Laravel?
  Lazy Loading: By default, accessing data in eloquent is "Lazy loaded"
  Eager Loading: This can be achieved using with() in Eloquent. 

21. How to get current environment in Laravel?
  $environment = App::environment();

22. What does ORM stand for?
  ORM stands for Object Relational Mapping

23. Name databases supported by Laravel.
  PostgreSQL
  SQL Server
  SQLite
  MySQL

24. Why are migrations important?
  Migrations are important because it allows you to share application by maintaining database consistency. Without migration, it is difficult to share any Laravel application. It also allows you to sync database.

25. Explain PHP artisan?
  An artisan is a command-line tool of Laravel. It provides commands that help you to build Laravel application without any hassle.

26. Ask question for the below commands:
  How to make controller?
    PHP artisan make:controller;
  How to make model?
    PHP artisan make:model;
  How to make Migration file?
    PHP artisan make:migration;
  How to make Middleware file?
    PHP artisan make:middleware;

27. How will you check table is exists or in the database?
  Use hasTable() Laravel function to check the desired table is exists in the database or not.

28. Define Laravel guard.
  Laravel guard is a special component that is used to find authenticated users. 

29. What is a session in Laravel?
  Session is used to pass user information from one web page to another. Laravel provides various drivers like a cookie, array, file, Memcached, and Redis to handle session data.

30. What is namespace in Laravel?
  A namespace allows a user to group the functions, classes, and constants under a specific name.

31. What is the default session timeout duration?
  The default Laravel session timeout duration is 2 hours.
