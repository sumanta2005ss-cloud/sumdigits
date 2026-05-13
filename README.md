#include<stdio.h>
int main(){

int n;
printf("enter a number : ");
scanf("%d",&n);

int sum=0;
int lastdigits;
while(n!=0){
    lastdigits=n%10;
    sum=sum+lastdigits;
}
n=n/10;

printf("\n this sum of given number %d",sum);




    return 0;
}
