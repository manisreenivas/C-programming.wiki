Welcome to the C-programming wiki!
sorting algorithums
/******************************************************************************

                            Online C Compiler.
                Code, Compile, Run and Debug C program online.
Write your code in this editor and press "Run" button to compile and execute it.

*******************************************************************************/

#include <stdio.h>
void bubblesort(){
    int arr[5] = {5,4,2,3,1};
    int n= sizeof(arr)/sizeof(arr[0]);
    printf("sizeof arr:%d\n",n);
    for(int i=0;i<n-1;i++){
        for(int j=0;j<n-1-i;j++){
            if(arr[j] > arr[j+1]){
                int temp = arr[j];
                arr[j]=arr[j+1];
                arr[j+1]=temp;
            }
        }
    }
    for(int m=0;m<n;m++){printf("Descendig order :%d\n",arr[m]);}

}
void insertionsort(){
    int arr[5] = {5,3,1,4,2};
    int j,key;
    for(int i =1;i<5;i++){
        
        key = arr[i];
        j=i-1;
        while(j >= 0 && arr[j] > key ){
            arr[j+1]=arr[j];
            j=j-1;
            
        }
        arr[j+1]=key;
        
    }
    for(int m=0;m<5;m++){printf("Descendig order :%d\n",arr[m]);} 
}
void selectionsort(){
     int arr[5] = {5,4,2,3,1};
    int n= sizeof(arr)/sizeof(arr[0]),temp;
    printf("sizeof arr:%d\n",n);
    int min;
    for(int i=0;i<n-1;i++){
         min=i;
        for(int j=i+1;j<n;j++){
           
            if(arr[j] < arr[min]){
                min = j;
            }
            
        }
             temp = arr[i];
                arr[i]=arr[min];
                arr[min]=temp;
            
        
    }
    for(int m=0;m<n;m++){printf("Descendig order :%d\n",arr[m]);}

}
int main()
{
    printf("Hello World\n");
    // bubblesort();
    // insertionsort();
    selectionsort();
    return 0;
}
