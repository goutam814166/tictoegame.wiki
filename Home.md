Welcome to the tictoegame wiki!
#include<stdio.h>
void check(char,char);
int end(void);

char  a[9]={'1','2','3','4','5','6','7','8','9'};
get_name()   /* Funcatio for get name*/
{
	printf("..................Tic toe Game .... Enjoy it.................");
}
void show()  /* Funcation for print layout*/
{
		printf("\n\n\n\t\t\t---|---|---\n");
	printf("\t\t\t  %c|  %c|  %c ",a[0],a[1],a[2] );
		printf("\n\t\t\t---|---|---\n");
		printf("\t\t\t  %c|  %c|  %c ",a[3],a[4],a[5] );
			printf("\n\t\t\t---|---|---\n");
			printf("\t\t\t  %c|  %c|  %c ",a[6],a[7],a[8] );
				printf("\n\t\t\t---|---|---\n");	
}
choose_name()   /* Choose the symbol of player1 and player 2*/
{
	printf("\n\t\t Symbol of player1: X ");
	
	printf("\n\t\t Symbol of player2: 0");
	}
	void start()  /* Take input from user who will start the game*/
	{ 
	char pa;
		printf(" \n Enter who will start the Game player 1 or player 2 =");
		scanf("%c",&pa);
	}
	int count=0;
 void play()     /* Take input from user which symbol and what value will print*/            
	{
		
		char p,s;
		printf("\n Enter the position:-");
			fflush(stdin);
		scanf("%c",&p);
		
		fflush(stdin);
		printf("\n Enter the Symbol:-");
		scanf("%c",&s);
		count++;
		check(p,s);   /* Input Check which place is  matching in array */
	}
	 void check(char k,char j)
	{
		int i;
			for(i=0;i<9;i++)
		{
			if(a[i]==k)
			{
				a[i]=j;
			}
		}
	}
	 int end() /* for check the who is won the match*/
	 {
	 	if((a[0]=='x'&& a[3]=='x'&&a[6]=='x')||(a[0]=='x'&& a[1]=='x'&&a[2]=='x')||(a[0]=='x'&& a[4]=='x'&&a[8]=='x'))
	 	return (100);
	else if((a[0]=='0'&& a[3]=='0'&&a[6]=='0')||(a[0]=='0'&& a[1]=='0'&&a[2]=='0')||(a[0]=='0'&& a[4]=='0'&&a[8]=='0'))
	return (200);
	else if((a[3]=='x'&& a[4]=='x'&&a[5]=='x')||(a[6]=='x'&& a[7]=='x'&&a[8]=='x')||(a[1]=='x'&& a[4]=='x'&&a[7]=='x')||(a[2]=='x'&& a[5]=='x'&&a[8]=='x'))
	 	return (100);
	 	else if((a[3]=='0'&& a[4]=='0'&&a[5]=='0')||(a[6]=='0'&& a[7]=='0'&&a[8]=='0')||(a[1]=='0'&& a[4]=='0'&&a[7]=='0')||(a[2]=='0'&& a[5]=='0'&&a[8]=='0'))
	 	return (200);
	else
	{
		return(300);
	}
	 }
void main()
{
	int j,k;
	char ch;
system("color 2e");
labell:	
get_name();
	show();
	choose_name();
	start();
		play();
		label:
		system("cls");
	show();
	play();
			k=end();
				system("cls");
				show();
				if(count<9)    /* Check the code input is less than 9*/
				{
				if(k==100)
				{
				
				printf("player 1 won the game");
				count=0;
			}
		else if(k==200)
		{
		
			printf("player 2 won the game");
			count=0;
		}
	else
	goto label;
		}

	else
	{
		printf("match is draw");
		count=0;
	}
	system("cls");
			printf("\n\n Do you want to play continuee...... Enter Y for yes and N for no...\n");
			fflush(stdin);
			scanf("%c",&ch);
			system("cls");
		if(ch=='y'||ch=='Y')
		{
			a[0]='1';
				a[1]='2';	a[2]='3';	a[3]='4';	a[4]='5';	a[5]='6';	a[6]='7';	a[7]='8';	a[8]='9';
				goto labell;
		}
		else  if(ch=='n'||ch=='N')
		{
			printf("Please Enter any key to exit");
	
			}
		
		
	}
	
