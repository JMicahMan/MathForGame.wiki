| Juan Manzanares |
|:---             |
| s188041         |
| Math for Games  |


## I. Requirements

1.  Description of Problem

    -**Name**: MathForGames
	
    -**Problem Statement**: Make a Math Library

    -**Problem Specifications**: Make it to have a 
	Vector2,Vector3,Vector4 as well as a Matrix3
    and Matrix4


2. Input Information

    -*N/A
3. Output Information

    -*N/A
4. User Interface Information

    -*N/A


##II. Design

1. System Architecture
    -Matrix3
         -- MatDat

		 -- TempDat

         -+ Matrix3()

         -+ Matrix3()

         -+ Matrix3()

         -+ operator*()

         -+ operator*()

         -+ operator float*()

         -+ operator[] ()

         -+ setRotateZ()

         -+ setRotateY()

         -+ setRotateX()


    -Matrix4

         -- MatDat

         -- TempDat

         -+ Matrix4()

         -+ Matrix4()

         -+ Matrix4()

         -+ operator*()

         -+ operator*()

         -+ operator float*()

         -+ operator[] ()

         -+ setRotateX()

         -+ setRotateY()

         -+ setRotateZ()
     

    -Vector2

         -- xpos1

         -- ypos1

         -+ Vector2()

         -+ Vector2()

         -+ getx()

         -+ gety()

         -+ operator+()

         -+ operator-()

         -+ operator*()

         -+ operator==()

         -+ operator!=()

         -+ magnitude()

         -+ normalise()

         -+ dot()

         -+ operator[]()

         -+ operator float*()

         -operator *()


    -Vector3

         -- xpos1

         -- ypos1

         -- zpos1

         -+ Vector3()

         -+ Vector3()

         -+ getx()

         -+ gety()

         -+ operator+()

         -+ operator-()

         -+ operator*()

         -+ operator==()

         -+ operator!=()

         -+ magnitude()

         -+ normalise()

         -+ dot()

         -+ cross()

         -+ operator[]()

         -+ operator float*()

         -operator *()


    -Vector4

         -- xpos1

         -- ypos1

         -- zpos1

         -- wpos1

         -+ Vector4()

         -+ Vector4()

         -+ getx()

         -+ gety()

    	 -+ operator+()

         -+ operator-()

         -+ operator*()

         -+ operator==()

         -+ operator!=()

         -+ magnitude()

         -+ normalise()

         -+ dot()

         -+ cross()

         -+ operator[]()

         -+ operator float*()

           -operator *()


    Object Information


        Class: Matrix3
            Name: MatDat
                Description: Holds data for Matrix3
                Type: float
                Range of Acceptable Values: float values
            Name: TempDat
                Description: Holds data for a temporary matrix that can 
                              be used in the other functions
                Type: float
                Range of Acceptable Values: float values
            Name: operator*
                Description: Multply a Matrix3 by another Matrix3
                Type: Matrix3
                Range of Acceptable Values: Matrix3 values
            Name: operator*     
                Description: Multply a Vector3 by a Matrix3
                Type: Vector3
                Range of Acceptable Values: Vector3 values                         
            Name: operator float*
                Description: Holds a floating point
                Type: float
                Range of Acceptable Values: float values
            Name: operator []
                Description: Index
                Type: Vector3
                Range of Acceptable Values: int values                         
            Name: setRotateZ
                Description: rotates Matrix3 along the z axis
                Type: void
                Range of Acceptable Values: N/A      
            Name: setRotateY     
                Description: rotates Matrix3 along the y axis
                Type: void
                Range of Acceptable Values: N/A                         
            Name: setRotateX  
                Description: rotates Matrix3 along the x axis
                Type: void
                Range of Acceptable Values: N/A      

        Class: Matrix4
            Name: MatDat
                Description: Holds data for Matrix4
                Type: float
                Range of Acceptable Values: float values
            Name: TempDat
                Description: Holds data for a temporary matrix that can 
                              be used in the other functions
                Type: float
                Range of Acceptable Values: float values
            Name: operator*
                Description: Multply a Matrix4 by another Matrix3
                Type: Matrix4
                Range of Acceptable Values: Matrix4 values
            Name: operator*     
                Description: Multply a Vector4 by a Matrix4
                Type: Vector4
                Range of Acceptable Values: Vector4 values                         
            Name: operator float*
                Description: Holds a floating point
                Type: float
                Range of Acceptable Values: float values
            Name: operator []
                Description: Index
                Type: Vector4
                Range of Acceptable Values: int values                         
            Name: setRotateX    
                Description: rotates Matrix4 along the x axis
                Type: void
                Range of Acceptable Values: N/A      
            Name: setRotateY     
                Description: rotates Matrix4 along the y axis
                Type: void
                Range of Acceptable Values: N/A                         
            Name: setRotateZ   
                Description: rotates Matrix4 along the z axis
                Type: void
                Range of Acceptable Values: N/A                        
            
        Class: Vector2
            Name: xpos1
                Description: holds the x position
                Type: float
                Range of Acceptable Values: float values
            Name: ypos1
                Description: holds the y position
                Type: float
                Range of Acceptable Values: float values
            Name: getx
                Description: returns xpos1   
                Type: float                       
                Range of Acceptable Values: float values                        
            Name: gety
                Description: returns ypos1
                Type: float                        
                Range of Acceptable Values: float values                        
            Name: operator+
                Description: adds two Vector2s together    
                Type: Vector2                        
                Range of Acceptable Values: Vector2 values                        
            Name: operator-
                Description: subtracts two Vector2s from eachother       
                Type: Vector2                      
                Range of Acceptable Values: Vector2 values                        
            Name: operator*
                Description: Multplies a Vector2 by a scaler    
                Type: Vector2                        
                Range of Acceptable Values: Vector2 values                        
            Name: operator==
                Description: checks to see if two Vector2s are equal   
                Type: bool                        
                Range of Acceptable Values: boolean values                        
            Name: operator!=
                Description: checks to see if two Vector2 aren't equal   
                Type: bool       
                Range of Acceptable Values: boolean values                        
            Name: magnitude
                Description: finds the magnitude of a Vector2  
                Type: float                        
                Range of Acceptable Values: float values                        
            Name: normalise
                Description: normalizes two Vector2s      
                Type: float                      
                Range of Acceptable Values: float values                        
            Name: dot
                Description: finds the dot product of two Vector2s    
                Type: float                       
                Range of Acceptable Values: float values                        
            Name: operator[]
                Description: Index    
                Type: float                        
                Range of Acceptable Values: int values                        
            Name: operator float*
                Description: Holds a floating point
                Type: float                       
                Range of Acceptable Values: float values    

        Class: Vector3
            Name: xpos1
                Description: holds the x position
                Type: float
                Range of Acceptable Values: float values
            Name: ypos1
                Description: holds the y position
                Type: float
                Range of Acceptable Values: float values
            Name: zpos1
                Description: holds the z position
                Type: float
                Range of Acceptable Values: float values            
            Name: getx
                Description: returns xpos1   
                Type: float                       
                Range of Acceptable Values: float values                        
            Name: gety
                Description: returns ypos1
                Type: float                        
                Range of Acceptable Values: float values
            Name: getz
                Description: returns zpos1
                Type: float
                Range of Acceptable Values: float values                            
            Name: operator+
                Description: adds two Vector3s together    
                Type: Vector3                        
                Range of Acceptable Values: Vector3 values                        
            Name: operator-
                Description: subtracts two Vector3s from eachother       
                Type: Vector3                      
                Range of Acceptable Values: Vector3 values                        
            Name: operator*
                Description: Multplies a Vector3 by a scaler    
                Type: Vector3                        
                Range of Acceptable Values: Vector3 values                        
            Name: operator==
                Description: checks to see if two Vector3s are equal   
                Type: bool                        
                Range of Acceptable Values: boolean values                        
            Name: operator!=
                Description: checks to see if two Vector3 aren't equal   
                Type: bool       
                Range of Acceptable Values: boolean values                        
            Name: magnitude
                Description: finds the magnitude of a Vector3  
                Type: float                        
                Range of Acceptable Values: float values                        
            Name: normalise
                Description: normalizes two Vector3s      
                Type: float                      
                Range of Acceptable Values: float values                        
            Name: dot
                Description: finds the dot product of two Vector3s    
                Type: float                       
                Range of Acceptable Values: float values
            Name: cross
                Description: finds the cross product of two Vector3s
                Type: Vector3
                Range of Acceptable Values: Vector3 values
            Name: operator[]
                Description: Index    
                Type: float                        
                Range of Acceptable Values: int values                        
            Name: operator float*
                Description: Holds a floating point
                Type: float                       
                Range of Acceptable Values: float values                        

        Class: Vector4
            Name: xpos1
                Description: holds the x position
                Type: float
                Range of Acceptable Values: float values
            Name: ypos1
                Description: holds the y position
                Type: float
                Range of Acceptable Values: float values
            Name: zpos1
                Description: holds the z position
                Type: float
                Range of Acceptable Values: float values
            Name: wpos1
                Description: holds the w position
                Type: float
                Range of Acceptable Values: float values                
            Name: getx
                Description: returns xpos1   
                Type: float                       
                Range of Acceptable Values: float values                        
            Name: gety
                Description: returns ypos1
                Type: float                        
                Range of Acceptable Values: float values
            Name: getz
                Description: returns zpos1
                Type: float
                Range of Acceptable Values: float values  
            Name: getw
                Description: returns wpos1
                Type: float
                Range of Acceptable Values: float values                              
            Name: operator+
                Description: adds two Vector4s together    
                Type: Vector4                        
                Range of Acceptable Values: Vector4 values                        
            Name: operator-
                Description: subtracts two Vector4s from eachother       
                Type: Vector4                      
                Range of Acceptable Values: Vector4 values                        
            Name: operator*
                Description: Multplies a Vector4 by a scaler    
                Type: Vector4                        
                Range of Acceptable Values: Vector4 values                        
            Name: operator==
                Description: checks to see if two Vector4s are equal   
                Type: bool                        
                Range of Acceptable Values: boolean values                        
            Name: operator!=
                Description: checks to see if two Vector4 aren't equal   
                Type: bool       
                Range of Acceptable Values: boolean values                        
            Name: magnitude
                Description: finds the magnitude of a Vector4  
                Type: float                        
                Range of Acceptable Values: float values                        
            Name: normalise
                Description: normalizes two Vector4s      
                Type: float                      
                Range of Acceptable Values: float values                        
            Name: dot
                Description: finds the dot product of two Vector4s    
                Type: float                       
                Range of Acceptable Values: float values
            Name: cross
                Description: finds the cross product of two Vector4s
                Type: Vector4
                Range of Acceptable Values: Vector4 values
            Name: operator[]
                Description: Index    
                Type: float                        
                Range of Acceptable Values: int values                        
            Name: operator float*
                Description: Holds a floating point
                Type: float                       
                Range of Acceptable Values: float values                        

3. User Interface GIF

    -N/A


##III. Implementation Documentation


**Matrix3.h**

```c++

#pragma once
#include <cmath>
#include "Vector2.h"
#include "Vector3.h"
#include "Vector4.h"

class Matrix3
{
private:

	float MatDat[3][3];
	float TempDat[3][3];

public:
	Matrix3();

	Matrix3(Vector3, Vector3, Vector3);

	Matrix3(
		float, float, float,
		float, float, float,
		float, float, float
	);

	

	
	Matrix3 operator * (Matrix3);
	Vector3 operator * (Vector3);

	operator float*();

	Vector3& operator[] (int);

	void setRotateZ(float);
	void setRotateY(float);
	void setRotateX(float);


};
'''



**Matrix4.h**

'''c++
#pragma once
#include <cmath>
#include "Vector2.h"
#include "Vector3.h"
#include "Vector4.h"

class Matrix4
{
private:

	float MatDat[4][4];
	float TempDat[4][4];

public:
	Matrix4();

	Matrix4(Vector4, Vector4, Vector4, Vector4);

	Matrix4(
		float, float, float, float,
		float, float, float, float,
		float, float, float, float,
		float, float, float, float
	);

	Matrix4 operator * (Matrix4);
	Vector4 operator * (Vector4);

	Vector4& operator[](int);

	operator float * ();


	void setRotateX(float);
	void setRotateY(float);
	void setRotateZ(float);


};

```



**Vector2.h**

```c++
#pragma once
#include <cmath>


class Vector2
{

private:
	float xpos1;
	float ypos1;

public:
	Vector2();
	Vector2(float, float);

	float getx();
	float gety();
	Vector2 operator + (Vector2& rhs);
	Vector2 operator - (Vector2& rhs);
	Vector2 operator * (float rhs);
	bool operator == (Vector2& rhs);
	bool operator != (Vector2& rhs);
	float magnitude();
	float normalise();
	float dot(Vector2& rhs);

	float operator[] (int index);
	operator float * ();

	


	

};
Vector2 operator *(float, Vector2);

```


**Vector3.h**

```c++
#pragma once
#include <cmath>



class Vector3
{

private:
	float xpos1;
	float ypos1;
	float zpos1;

public:
	Vector3();
	Vector3(float, float, float);

	float getx();
	float gety();
	float getz();
	Vector3 operator + (Vector3& rhs);
	Vector3 operator - (Vector3& rhs);
	Vector3 operator * (float rhs);
	bool operator == (Vector3& rhs);
	bool operator != (Vector3& rhs);
	float magnitude();
	float normalise();
	float dot(Vector3& rhs);
	Vector3 cross(Vector3);
	float operator[] (int index);
	operator float* ();





};
Vector3 operator *(float, Vector3);
```


**Vector4.h**

```c++
#pragma once
#include <cmath>



class Vector4
{

private:
	float xpos1;
	float ypos1;
	float zpos1;
	float wpos1;

public:
	Vector4();
	Vector4(float, float, float, float);

	float getx();
	float gety();
	float getz();
	float getw();
	Vector4 operator + (Vector4& rhs);
	Vector4 operator - (Vector4& rhs);
	Vector4 operator * (float rhs);
	bool operator == (Vector4& rhs);
	bool operator != (Vector4& rhs);
	float magnitude();
	float normalise();
	float dot(Vector4& rhs);
	Vector4 cross(Vector4);
	float operator[] (int index);
	operator float* ();






};

Vector4 operator *(float, Vector4);
```


**Matrix3.cpp**

```c++
#include "Matrix3.h"

Matrix3::Matrix3()
{
	MatDat[0][0] = 1;
	MatDat[1][0] = 0;
	MatDat[2][0] = 0;
	MatDat[0][1] = 0;
	MatDat[1][1] = 1;
	MatDat[2][1] = 0;
	MatDat[0][2] = 0;
	MatDat[1][2] = 0;
	MatDat[2][2] = 1;

	TempDat[0][0] = 1;
	TempDat[1][0] = 0;
	TempDat[2][0] = 0;
	TempDat[0][1] = 0;
	TempDat[1][1] = 1;
	TempDat[2][1] = 0;
	TempDat[0][2] = 0;
	TempDat[1][2] = 0;
	TempDat[2][2] = 1;

}

Matrix3::Matrix3(Vector3 x, Vector3 y, Vector3 z)
{
	for (int i = 0; i < 3; i++)
	{
		MatDat[i][0] = x[i];
		TempDat[i][0] = x[i];
	}

	for (int i = 0; i < 3; i++)
	{
		MatDat[i][1] = y[i];
		TempDat[i][0] = y[i];
	}

	for (int i = 0; i < 3; i++)
	{
		MatDat[i][2] = z[i];
		TempDat[i][0] = z[i];
	}



}

Matrix3::Matrix3(float a, float b, float c, float d, float e, float f, float g, float h, float i)
{
	MatDat[0][0] = a;
	MatDat[1][0] = b;
	MatDat[2][0] = c;
	MatDat[0][1] = d;
	MatDat[1][1] = e;
	MatDat[2][1] = f;
	MatDat[0][2] = g;
	MatDat[1][2] = h;
	MatDat[2][2] = i;

	TempDat[0][0] = a;
	TempDat[1][0] = b;
	TempDat[2][0] = c;
	TempDat[0][1] = d;
	TempDat[1][1] = e;
	TempDat[2][1] = f;
	TempDat[0][2] = g;
	TempDat[1][2] = h;
	TempDat[2][2] = i;

}



Matrix3 Matrix3::operator*(Matrix3 rhs)
{
	Matrix3 MatProd;

	for (int i = 0; i < 3; i++)
	{
		for (int j = 0; j < 3; j++)
		{
			MatProd.MatDat[i][j] = MatDat[i][0] * rhs.MatDat[0][j] + MatDat[i][1] * rhs.MatDat[1][j]
				+ MatDat[i][2] * rhs.MatDat[2][j];
			return MatProd;
		}
	}


}

Vector3 Matrix3::operator*(Vector3 rhs)
{
	Vector3 MatVecProd;

	for (int i=0;i<3;i++)
	{
		MatVecProd[i] == MatDat[0][i] * rhs[i]+
					   	 MatDat[1][i] * rhs[i]+
						 MatDat[2][i] * rhs[i];
	}

	return MatVecProd;
}

Matrix3::operator float*()
{
	return MatDat[0];
}

Vector3 & Matrix3::operator[](int C)
{

	if (C == 0)
	{
		Vector3 V;
	 V = Vector3 (TempDat[0][0],
			      TempDat[1][0],
			      TempDat[2][0]);

	 return V;
	}
	
	if (C == 1)
	{
		Vector3 V;
		V = Vector3(TempDat[0][1],
			        TempDat[1][1],
					TempDat[2][1]);

		return V;
	}

	if (C == 2)
	{
		Vector3 V;
		V = Vector3(TempDat[0][2],
					TempDat[1][2],
					TempDat[2][2]);

		return V;
	}


}

void Matrix3::setRotateZ(float rad)
{
	Matrix3 z = Matrix3(
		cos(rad), sin(rad), 0.0f,
		-sin(rad), cos(rad), 0.0f, 
		0.0f, 0.0f, 1);

	for (int i = 0; i < 3; i++)
	{
		for (int j = 0; j < 3; j++)
		{
			MatDat[j][i] = TempDat[0][i] * z.MatDat[j][0] +
						   TempDat[1][i] * z.MatDat[j][1] +
						   TempDat[2][i] * z.MatDat[j][2];
		}
	}
}

void Matrix3::setRotateY(float rad)
{

	Matrix3 y = Matrix3(cos(rad), 0.0f, -sin(rad), 
						0.0f, 1, 0.0f,
						sin(rad), 0.0f, cos(rad));
	for (int i = 0; i < 3; i++)
	{
		for (int j = 0; j < 3; j++)
		{
			MatDat[j][i] = TempDat[0][i] * y.MatDat[j][0] +
						   TempDat[1][i] * y.MatDat[j][1] +
						   TempDat[2][i] * y.MatDat[j][2];
		}
	}

}

void Matrix3::setRotateX(float rad)
{

	Matrix3 x = Matrix3(1, 0.0f, 0.0f, 0.0f, cos(rad), sin(rad), 0.0f, -sin(rad), cos(rad));
	for (int i = 0; i < 3; i++)
	{
		for (int j = 0; j < 3; j++)
		{
			MatDat[j][i] =  TempDat[0][i] * x.MatDat[j][0] +
							TempDat[1][i] * x.MatDat[j][1] +
				            TempDat[2][i] * x.MatDat[j][2];
		}
	}

}
```




**Matrix4.cpp**

```c++
#include "Matrix4.h"

Matrix4::Matrix4()
{
	MatDat[0][0] = 1;
	MatDat[1][0] = 0;
	MatDat[2][0] = 0;
	MatDat[3][0] = 0;
	MatDat[0][1] = 0;
	MatDat[1][1] = 1;
	MatDat[2][1] = 0;
	MatDat[3][1] = 0;
	MatDat[0][2] = 0;
	MatDat[1][2] = 0;
	MatDat[2][2] = 1;
	MatDat[3][2] = 0;
	MatDat[0][3] = 0;
	MatDat[1][3] = 0;
	MatDat[2][3] = 0;
	MatDat[3][3] = 1;

	TempDat[0][0] = 1;
	TempDat[1][0] = 0;
	TempDat[2][0] = 0;
	TempDat[3][0] = 0;
	TempDat[0][1] = 0;
	TempDat[1][1] = 1;
	TempDat[2][1] = 0;
	TempDat[3][1] = 0;
	TempDat[0][2] = 0;
	TempDat[1][2] = 0;
	TempDat[2][2] = 1;
	TempDat[3][2] = 0;
	TempDat[0][3] = 0;
	TempDat[1][3] = 0;
	TempDat[2][3] = 0;
	TempDat[3][3] = 1;


}

Matrix4::Matrix4(Vector4 x, Vector4 y, Vector4 z, Vector4 w)
{
	for (int i = 0; i < 3; i++)
	{
		MatDat[i][0] = x[i];
		TempDat[i][0] = x[i];
	}

	for (int i = 0; i < 3; i++)
	{
		MatDat[i][1] = y[i];
		TempDat[i][0] = y[i];
	}

	for (int i = 0; i < 3; i++)
	{
		MatDat[i][2] = x[i];
		TempDat[i][0] = x[i];
	}

	for (int i = 0; i < 4; i++)
	{
		MatDat[i][3] = z[i];
		TempDat[i][3] = z[i];
	}


}

Matrix4::Matrix4(float a, float b, float c, float d, float e, float f, float g, float h, float i, float j, float k, float l, float m, float n, float o, float p)
{
	MatDat[0][0] = a;
	MatDat[1][0] = b;
	MatDat[2][0] = c;
	MatDat[3][0] = d;
	MatDat[0][1] = e;
	MatDat[1][1] = f;
	MatDat[2][1] = g;
	MatDat[3][1] = h;
	MatDat[0][2] = i;
	MatDat[1][2] = c;
	MatDat[2][2] = d;
	MatDat[3][2] = e;
	MatDat[0][3] = f;
	MatDat[1][3] = g;
	MatDat[2][3] = h;
	MatDat[3][3] = i;


	TempDat[0][0] = a;
	TempDat[1][0] = b;
	TempDat[2][0] = c;
	TempDat[3][0] = d;
	TempDat[0][1] = e;
	TempDat[1][1] = f;
	TempDat[2][1] = g;
	TempDat[3][1] = h;
	TempDat[0][2] = i;
	TempDat[1][2] = c;
	TempDat[2][2] = d;
	TempDat[3][2] = e;
	TempDat[0][3] = f;
	TempDat[1][3] = g;
	TempDat[2][3] = h;
	TempDat[3][3] = i;

}






Matrix4 Matrix4::operator*(Matrix4 rhs)
{
	Matrix4 MatProd;

	for (int i = 0; i < 3; i++)
	{
		for (int j = 0; j < 3; j++)
		{
			MatProd.MatDat[i][j] = MatDat[i][0] * rhs.MatDat[0][j] + MatDat[i][1] * rhs.MatDat[1][j]
				+ MatDat[i][2] * rhs.MatDat[2][j] + MatDat[i][3] * rhs.MatDat[3][j];
			return MatProd;
		}
	}


}

Vector4 Matrix4::operator*(Vector4 rhs)
{
	Vector4 MatVecProd;

	for (int i = 0; i<3; i++)
	{
		MatVecProd[i] == MatDat[0][i] * rhs[i] + MatDat[1][i] * rhs[i] + MatDat[2][i] * rhs[i] + 
			MatDat[3][i] * rhs[i];
	}

	return MatVecProd;

}

Vector4 & Matrix4::operator[](int C)
{
	if (C == 0)
	{
		Vector4 V;
		V = Vector4(TempDat[0][0],
					TempDat[1][0],
					TempDat[2][0],
					TempDat[3][0]);

		return V;
	}

	if (C == 1)
	{
		Vector4 V;
		V = Vector4(TempDat[0][1],
				    TempDat[1][1],
					TempDat[2][1],
					TempDat[3][1]);

		return V;
	}

	if (C == 2)
	{
		Vector4 V;
		V = Vector4(TempDat[0][2],
					TempDat[1][2],
					TempDat[2][2],
					TempDat[3][2]);

		return V;
	}

	if (C == 3)
	{
		Vector4 V;
		V = Vector4(TempDat[0][3],
					TempDat[1][3],
					TempDat[2][3],
					TempDat[3][3]);

		return V;
	}

}

Matrix4::operator float*()
{
	return MatDat[0];
}

void Matrix4::setRotateX(float rad)
{
	Matrix4 x = Matrix4(1, 0.0f, 0.0f, 0.0f,
						0.0f, cos(rad), sin(rad), 0.0f,
						0.0f, -sin(rad), cos(rad), 0.0f,
						0.0f, 0.0f, 0.0f, 1);
	
						
	for (int i = 0; i < 4; i++)
	{
		for (int j = 0; j < 4; j++)
		{
			MatDat[i][j] =  TempDat[0][i] * x.MatDat[j][0] +
							TempDat[1][i] * x.MatDat[j][1] +
							TempDat[2][i] * x.MatDat[j][2] +
							TempDat[3][i] * x.MatDat[j][3];

		}
	}

}

void Matrix4::setRotateY(float rad)
{

	Matrix4 y = Matrix4(cos(rad), 0.0f, -sin(rad), 0.0f,
						0.0f, 1, 0.0f, 0.0f,
						sin(rad), 0.0f, cos(rad), 0.0f,
						0.0f, 0.0f, 0.0f, 1);
	for (int i = 0; i < 4; i++)
	{
		for (int j = 0; j < 4; j++)
		{
			MatDat[i][j] =  TempDat[0][i] * y.MatDat[j][0] +
							TempDat[1][i] * y.MatDat[j][1] +
							TempDat[2][i] * y.MatDat[j][2] +
							TempDat[3][i] * y.MatDat[j][3];
		}
	}

}

void Matrix4::setRotateZ(float rad)
{
	Matrix4 z = Matrix4(cos(rad), sin(rad), 0.0f, 0.0f,
						-sin(rad),cos(rad), 0.0f, 0.0f,
						0.0f, 0.0f, 1, 0.0f, 
						0.0f, 0.0f, 0.0f, 1);

	for (int i = 0; i < 4; i++)
	{
		for (int j = 0; j < 4; j++)
		{
			MatDat[i][j] =  TempDat[0][i] * z.MatDat[j][0] +
							TempDat[1][i] * z.MatDat[j][1] +
							TempDat[2][i] * z.MatDat[j][2] +
							TempDat[3][i] * z.MatDat[j][3];
		}
	}

}

```



**Vector2.cpp**

```c++
#include "Vector2.h"
#include <cmath>



Vector2::Vector2()
{

}

Vector2::Vector2(float x, float y)
{
	xpos1 = x;
	ypos1 = y;

}

float Vector2::getx()
{
	return xpos1;
}

float Vector2::gety()
{
	return ypos1;
}

Vector2 Vector2::operator+(Vector2& rhs)
{
	float add1 = xpos1 + rhs.getx();
	float add2 = ypos1 + rhs.gety();
	Vector2 addtru(add1, add2);
	return addtru;
}

Vector2 Vector2::operator-(Vector2& rhs)
{
	float minus1 = xpos1 - rhs.getx();
	float minus2 = ypos1 - rhs.gety();
	Vector2 minustru(minus1, minus2);
	return minustru;
}

Vector2 Vector2::operator*(float rhs)
{
	xpos1 *= rhs;
	ypos1 *= rhs;

	return *this;
}

bool Vector2::operator==(Vector2 & rhs)
{
	if ((xpos1 == rhs.getx()) && (ypos1 == rhs.gety()))
	{
		return true;
	}
	else
	{
		return false;
	}
}

bool Vector2::operator!=(Vector2 & rhs)
{
	if ((xpos1 != rhs.getx()) && (ypos1 != rhs.gety()))
	{
		return true;
	}
	else
	{
		return false;
	}
}

float Vector2::magnitude()
{
	float xsqur = xpos1 * xpos1;
	float ysqur = ypos1 * ypos1;
	float mag = sqrt(xsqur + ysqur);
	return mag;
}

float Vector2::normalise()
{
	float xsqur = xpos1 * xpos1;
	float ysqur = ypos1 * ypos1;
	float mag = sqrt(xsqur + ysqur);
	float normpt1 = xpos1 / mag;
	float normpt2 = ypos1 / mag;
	float norm = (normpt1, normpt2);

	return norm;
}

float Vector2::dot(Vector2 & rhs)
{
	float dotprod = (xpos1 * rhs.getx()) + (ypos1 * rhs.gety());
	return dotprod;
}


float Vector2::operator[](int index)
{
	if (index == 0)
	{
		return xpos1;
	}

	else if (index == 1)
	{
		return ypos1;
	}
	
	else
	{
		return 0;
	}
}

Vector2::operator float*()
{
	float f[2] = { xpos1, ypos1 };
	return &f[0];

}

Vector2 operator*(float rhs, Vector2 stndin)
{
	
	float prod1 = stndin.getx() * rhs;
	float prod2 = stndin.gety() * rhs;
	Vector2 prod = Vector2(prod1, prod2);
	return prod;
}
```



**Vector3.cpp**

```c++
#include "Vector3.h"
#include <cmath>



Vector3::Vector3()
{
}

Vector3::Vector3(float x, float y, float z)
{
	xpos1 = x;
	ypos1 = y;
	zpos1 = z;

}

float Vector3::getx()
{
	return xpos1;
}

float Vector3::gety()
{
	return ypos1;
}

float Vector3::getz()
{
	return zpos1;
}

Vector3 Vector3::operator+(Vector3& rhs)
{
	float add1 = xpos1 + rhs.getx();
	float add2 = ypos1 + rhs.gety();
	float add3 = zpos1 + rhs.getz();
	Vector3 addtru(add1, add2, add3);
	return addtru;
}

Vector3 Vector3::operator-(Vector3& rhs)
{
	float minus1 = xpos1 - rhs.getx();
	float minus2 = ypos1 - rhs.gety();
	float minus3 = zpos1 - rhs.getz();
	Vector3 minustru(minus1, minus2, minus3);
	return minustru;
}

Vector3 Vector3::operator*(float rhs)
{

	xpos1 *= rhs;
	ypos1 *= rhs;
	zpos1 *= rhs;

	return *this;
}

bool Vector3::operator==(Vector3 & rhs)
{
	if ((xpos1 == rhs.getx()) && (ypos1 == rhs.gety()) && (zpos1 == rhs.getz()))
	{
		return true;
	}
	else
	{
		return false;
	}
}

bool Vector3::operator!=(Vector3 & rhs)
{
	if ((xpos1 != rhs.getx()) && (ypos1 != rhs.gety()) && (zpos1 != rhs.getz()))
	{
		return true;
	}
	else
	{
		return false;
	}
}

float Vector3::magnitude()
{
	float xsqur = xpos1 * xpos1;
	float ysqur = ypos1 * ypos1;
	float zsqur = zpos1 * zpos1;
	float mag = sqrt(xsqur + ysqur + zsqur);
	return mag;
}

float Vector3::normalise()
{
	float xsqur = xpos1 * xpos1;
	float ysqur = ypos1 * ypos1;
	float zsqur = zpos1 * zpos1;
	float mag = sqrt(xsqur + ysqur + zsqur);
	float normpt1 = xpos1 / mag;
	float normpt2 = ypos1 / mag;
	float normpt3 = zpos1 / mag;
	float norm = (normpt1, normpt2, normpt3);

	return norm;
}

float Vector3::dot(Vector3 & rhs)
{
	float dotprod = (xpos1 * rhs.getx()) + (ypos1 * rhs.gety()) + (zpos1 * rhs.getz());
	return dotprod;
}

Vector3 Vector3::cross(Vector3 rhs)
{
	return Vector3(ypos1 * rhs.zpos1 - zpos1 * rhs.ypos1,
		zpos1 * rhs.xpos1 - xpos1 * rhs.zpos1,
		xpos1 * rhs.ypos1 - ypos1 * rhs.xpos1);
}

float Vector3::operator[](int index)
{
	if (index == 0)
	{
		return xpos1;
	}

	else if (index == 1)
	{
		return ypos1;
	}

	else if (index == 2)
	{
		return zpos1;
	}

	else
	{
		return 0;
	}
}

Vector3::operator float*()
{
	float f[3] = { xpos1, ypos1, zpos1 };
	return &f[0];
}

Vector3 operator*(float rhs, Vector3 stndin)
{
	{

		float prod1 = stndin.getx() * rhs;
		float prod2 = stndin.gety() * rhs;
		float prod3 = stndin.getz() * rhs;
		Vector3 prod = Vector3(prod1, prod2, prod3);
		return prod;
	}

}
```




**Vector4.cpp**

```c++
#include "Vector4.h"
#include <cmath>



Vector4::Vector4()
{
}

Vector4::Vector4(float x, float y, float z, float w)
{
	xpos1 = x;
	ypos1 = y;
	zpos1 = z;
	wpos1 = w;

}

float Vector4::getx()
{
	return xpos1;
}

float Vector4::gety()
{
	return ypos1;
}

float Vector4::getz()
{
	return zpos1;
}

float Vector4::getw()
{
	return wpos1;
}

Vector4 Vector4::operator+(Vector4& rhs)
{
	float add1 = xpos1 + rhs.getx();
	float add2 = ypos1 + rhs.gety();
	float add3 = zpos1 + rhs.getz();
	float add4 = wpos1 + rhs.getw();
	Vector4 addtru(add1, add2, add3, add4);
	return addtru;
}

Vector4 Vector4::operator-(Vector4& rhs)
{
	float minus1 = xpos1 - rhs.getx();
	float minus2 = ypos1 - rhs.gety();
	float minus3 = zpos1 - rhs.getz();
	float minus4 = wpos1 - rhs.getw();
	Vector4 minustru(minus1, minus2, minus3, minus4);
	return minustru;
}

Vector4 Vector4::operator*(float rhs)
{

	xpos1 *= rhs;
	ypos1 *= rhs;
	zpos1 *= rhs;
	wpos1 *= rhs;

	return *this;
}

bool Vector4::operator==(Vector4 & rhs)
{
	if ((xpos1 == rhs.getx()) && (ypos1 == rhs.gety()) && (zpos1 == rhs.getz()) && (zpos1 == rhs.getw()))
	{
		return true;
	}
	else
	{
		return false;
	}
}

bool Vector4::operator!=(Vector4 & rhs)
{
	if ((xpos1 != rhs.getx()) && (ypos1 != rhs.gety()) && (zpos1 != rhs.getz()) && (zpos1 != rhs.getw()))
	{
		return true;
	}
	else
	{
		return false;
	}
}

float Vector4::magnitude()
{
	float xsqur = xpos1 * xpos1;
	float ysqur = ypos1 * ypos1;
	float zsqur = zpos1 * zpos1;
	float wsqur = wpos1 * wpos1;
	float mag = sqrt(xsqur + ysqur + zsqur + wsqur);
	return mag;
}

float Vector4::normalise()
{
	float xsqur = xpos1 * xpos1;
	float ysqur = ypos1 * ypos1;
	float zsqur = zpos1 * zpos1;
	float wsqur = wpos1 * wpos1;
	float mag = sqrt(xsqur + ysqur + zsqur + wsqur);
	float normpt1 = xpos1 / mag;
	float normpt2 = ypos1 / mag;
	float normpt3 = zpos1 / mag;
	float normpt4 = wpos1 / mag;
	float norm = (normpt1, normpt2, normpt3, normpt4);

	return norm;
}

float Vector4::dot(Vector4 & rhs)
{
	float dotprod = (xpos1 * rhs.getx()) + (ypos1 * rhs.gety()) + (zpos1 * rhs.getz()) + (wpos1 * rhs.getw());
	return dotprod;
}

Vector4 Vector4::cross(Vector4 rhs)
{
	
	return Vector4(ypos1 * rhs.zpos1 - zpos1 * rhs.ypos1,
		zpos1 * rhs.xpos1 - xpos1 * rhs.zpos1,
		xpos1 * rhs.ypos1 - ypos1 * rhs.xpos1,
		0.0f);

}

float Vector4::operator[](int index)
{
	if (index == 0)
	{
		return xpos1;
	}

	else if (index == 1)
	{
		return ypos1;
	}

	else if (index == 2)
	{
		return zpos1;
	}

	else if (index == 3)
	{
		return wpos1;
	}

	else
	{
		return 0;
	}
}

Vector4::operator float*()
{
	float f[4] = { xpos1, ypos1, zpos1, wpos1 };
	return &f[0];
}

Vector4 operator*(float rhs, Vector4 stndin)
{
	{

		float prod1 = stndin.getx() * rhs;
		float prod2 = stndin.gety() * rhs;
		float prod3 = stndin.getz() * rhs;
		float prod4 = stndin.getw() * rhs;
		Vector4 prod = Vector4(prod1, prod2, prod3, prod4);
		return prod;
	}

}

```
