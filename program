#include <stdio.h>
#include <stdlib.h>
#include <math.h>
#define PI 3.14159

double pi(int c,int N)
{
    double genpi = 4.0*((double)c/N);
    return genpi;
}

int main()
{
    double N, x, y, asspi;
    int c = 0;
    printf("Assuming a circle with radius 1 and hence a square with side 2. the origin assumed to be (0,0)\n");
    printf("Enter the number of random points to be generated inside the square : ");
    scanf("%lf", &N);
    
    for(int i =0; i<N;i++)
    {
        x = 2.0 * rand() / RAND_MAX - 1.0;
        //RAND_MAX is set to be local to the computer dividing rand()/RAND_MAX gives you decimal bwtn 0 and 1
        y = 2.0 * rand() / RAND_MAX - 1.0;
        if((x*x+y*y)<=1)
        {
            c++;
        }
    }
    printf("The number of points inside the circle: %d.\n\n",c);
    asspi=pi(c,N);
    printf("The Monte Carlo assumed PI is %lf.\n\n",asspi);
    printf("The actual PI is %lf.\n\n", PI);
    
    
    printf("Percentage error is %lf percent.",(fabs(asspi - PI) / PI) * 100);
}
