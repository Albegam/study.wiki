https://www.hackerrank.com/challenges/30-data-types/forum/comments/130218  

So if we use scanf("%[^\n]"), we will not get the line we wanted because it will stop taking new line as it got earlier.So we need to skip the new line before taking input of string till new line.  
As I said earlier we can use \n inside scanf() to skip that new line  