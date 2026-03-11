# Data-structure-program-26
#include <stdio.h>
Int stack[20], top=-1;
Void push(int x){
 Stack[++top]=x;
}
Int pop(){
 Return stack[top--];
}
Int main(){
 Char exp[]=”56+2*”;
 Int I,a,b;
 For(i=0; exp[i]!=’\0’; i++){
 If(exp[i]>=’0’ && 
exp[i]<=’9’)
 Push(exp[i]-‘0’);
 Else{
 B=pop();
 A=pop();
 If(exp[i]==’+’)
 Push(a+b);
 Else if(exp[i]==’*’)
 }
 Printf(“Postfix Expression: 
56+2*\n”);
 Printf(“Result = %d”,pop());
 Return 0;
}
OUTPUT 
Postfix Expression: 56+2*
Result = 22
