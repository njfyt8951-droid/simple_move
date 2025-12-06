#include<iostream>
#include<conio.h>
using namespace std;

int main(int argc, char *argv[]){
	   int x = 40 ;
	   int y = 12 ;
	   char command;
	   
	      gotoxy(x, y);
	      textcolor(BLUE);
	      cout << "●";
	      
	  do {
	   
	       command= getch();
	      
	      gotoxy(x, y);
	      cout <<"     ";
	      
	       switch(command){
	       case 'w':
  	         y--;
	           break;
	       case 's':
	           y++;
	           break;
	       case 'a':
	           x--;
	           break;
	       case 'd' :
	           x++;
	           break;
	       }
	       gotoxy(x,  y);
	       textcolor(BLUE);
	       cout << "●";
	       
	     }  while (true) ;
}   
