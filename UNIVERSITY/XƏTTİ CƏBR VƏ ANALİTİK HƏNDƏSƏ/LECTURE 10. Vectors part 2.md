# [[Xətti cəbr və Analitik həndəsə (roadmap)|BACK]] 

#linear_algebra 
## Paragraph 10.1 Cross product(vector product)
>[!tip] Define 1.
>If you can point your thumb upwards in positive z-axis direction while you using the remaining four fingers to rotate x-axis towards to y-axis, then it is called **right-handed method**
>
>if we do the same thing with left hand it called **left handed system**

>[!tip] Definition 2 
>The cross product of the vectors $\overrightarrow{a}$ and $\overrightarrow{b}$ is denoted by $\overrightarrow{a}+\overrightarrow{b}$ which satisfied a 3 following condition.
>1) the magnificition of cross product is area of paraleloghram on there $|a+b|=|a|*|b|*cos\phi$ setup , where if single between $\phi$ id angle between this vectors
>2) The vectors a,b and $a*b$   are mutually perpendicular
>3) The vectors a,b and $a*b$  are right-handed system the cross product is a vector not a scalar 

>[!important] Properties
>1) $a*b=b*a$  --->anticommutative
>2) $a*(b+c) = a*b + a*c$ ---> distrubitive
>3) $(x*a)*b=x*(a*b)$ associative 
>4) $a*a=0$  
>5) $a*b=0$ if and only they are paralel

## 10.2 Computing the cross product
The cross product of the vectors a = ($x_1,y_1,z_1$) are b=($x_2,y_2,z_2$)can be found as 
$$
a*b =\begin{bmatrix}
i & d & k\\
x_1 & y_1 & z_1\\
x_2 & y_2 & z_2\\
\end{bmatrix}
= i*(-1)^{1+1}*\begin{bmatrix} y_1 & z_1 \\ y_2 & z_2\end{bmatrix}+j*(-1)^{1+2}\begin{bmatrix} x_1 & z_1 \\ x_2 & z_2\end{bmatrix}+k*(-1)^{1+3}\begin{bmatrix} x_1 & y_1 \\ x_2 & y_2\end{bmatrix}=
\begin{bmatrix} y_1 & z_1 \\ y_2 & z_2\end{bmatrix}*i-\begin{bmatrix} x_1 & z_1 \\ x_2 & z_2\end{bmatrix}*j+\begin{bmatrix} x_1 & y_1 \\ x_2 & y_2\end{bmatrix}=\begin{bmatrix} y_1 & z_1 \\ y_2 & z_2\end{bmatrix}*i-\begin{bmatrix} z_1 & x_1 \\ z_2 & x_2\end{bmatrix}*j+\begin{bmatrix} x_1 & y_1 \\ x_2 & y_2\end{bmatrix}
$$


### TASK 1.Find the cross product of the vectors:
$$
\overrightarrow{a}=(1;2;3) \quad \overrightarrow{b}=(-3;4;-5)\\\\\\
\overrightarrow{a}*\overrightarrow{b}=\begin{bmatrix} i & j & k\\ 1 & 2 & 3 \\ -3 & 4 & -5 \end{bmatrix} = i*\begin{bmatrix} 2 & 3 \\ 4 & -5 \end{bmatrix}-j*\begin{bmatrix} 1 & 3 \\ -3 & -5 \end{bmatrix}+\begin{bmatrix} 1 & 2 \\ -3 & -4 \end{bmatrix}=-22i-4j+10k
$$


### TASK 2.Find the area of parallelogram on the vector:
$$
\overrightarrow{a}=2i+3j-4k \quad \overrightarrow{b}=-i+j-2k\\\\\\
\overrightarrow{a}*\overrightarrow{b}=
\begin{bmatrix} i & j & k\\ 2 & 3 & -4\\ -1 & 1 & -2 \end{bmatrix}=-6i+4j+2k+3k+4i+4j=-2+8j+5k \\\\
|\overrightarrow{a}|*|\overrightarrow{b}| = \sqrt{{-2}^2+8^2+5^2} = \sqrt{93}
$$

### TASK 3.Find area of triangle on the vectors:
$$
\overrightarrow{a}=(4;2;-1) \quad \overrightarrow{b}=(1;-7;5)\\\\
\overrightarrow{a}*\overrightarrow{b}=
\begin{bmatrix} i & j & k \\ 4 & 2 & -1 \\ 1 & -7 & 5 \end{bmatrix} = 10i-28k-j-2k-7i-20j=3i-21j-30k\\\\
S_{\Delta}=\frac12*|\overrightarrow{a}*\overrightarrow{b}|=\frac12*\sqrt{3^{2}+(-21)^2+(-30)^2}=\frac12\sqrt{1350}
$$
## 10.3 Scalar triple product(mixed product)
Scalar triple product is dot product of one of the vectors with cross product another two.Mixed product is denoted by $\overrightarrow{a}*(\overrightarrow{b}*\overrightarrow{c})$ or $\overrightarrow{a}*(\overrightarrow{b}*\overrightarrow{c})$ 
Geometrically magnitude of mixed product is a volume of paralelipiped on the these vectors.
>[!important] Properiters
>1) $a*(b*c)=b(a*c)=c(a*b)$
>2) $ax(b*c)=-a(b*c)$
>3) $a(a*b) = b(a*a) = 0$ 
## Computing of mixed product
Mixed product of the vectors $a(x_1,y_1,z_1)$; $b(x_2,y_2,z_2)$ and $c(x_3,y_3,z_3)$ are be found as 
$$
\overrightarrow{a}*\overrightarrow{b}*\overrightarrow{c}=\begin{bmatrix}
x_1 & y_1 & z_1\\
x_2 & y_2 & z_2\\
x_3 & y_3 & z_3
\end{bmatrix}
$$

### TASK 1.Find the $\overrightarrow{a}\overrightarrow{b}\overrightarrow{c}$ , where $\overrightarrow{a}=(1,2,5),\overrightarrow{b}=(2,3,-3),\overrightarrow{c}=(4,-1,1)$ 
$$
\overrightarrow{a}\overrightarrow{b}\overrightarrow{c}=
\begin{bmatrix} 1 & 2 & 5 \\ 2 & 3 & -3 \\ 4 & -1 & 1\end{bmatrix}=
3-24-10-60-3-4=-98
$$
### TASK 2.Find volume of the parallelepiped on the vectors :
$$
\overrightarrow{a}=-i+2j+3k$\quad \overrightarrow{b}=3i+4j-k\quad\overrightarrow{c}=-2i+10j-3k \\\\

\begin{bmatrix} -1 & 2 & 3 \\ 3 & 4 & -1  \\ -2 & 10 & -3\end{bmatrix}
=12 + 4 + 90+24-10+18=138
$$



>[!warning]-
>Dot product ---> $\bullet$
>Cross product ---> $\times$
