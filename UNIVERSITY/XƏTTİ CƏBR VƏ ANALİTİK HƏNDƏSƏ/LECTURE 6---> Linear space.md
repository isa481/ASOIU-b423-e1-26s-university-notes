#linear_algebra
# [[Xətti cəbr və Analitik həndəsə (roadmap)|BACK]] 
## Paragraph 6.1 Linear space
Consider a set R with elements x,y,z which are $x + y \in R$  for all elements $x \in R$ and $y \in R$ and $\lambda*x\in R$ is defined for any element $x\in R$ and  for any real number $\lambda$ .

If addition and multiplication of any from this set R satisfy conditions:
1) $x+y=y+z$
2) $x+(y+z)=x+(y+z)$ 
3) There is $a$ number $0$ , such that $x+0=x$ 
4) There is a $a$ number 1, such that $x*1=x$ 
5) There is a number y, such that $x+y=0$ where $y=-x$ 
6) $\lambda*(\mu+y)=(\lambda*\mu)*y$ 
7) $\lambda*(x+y)=\lambda*x+\lambda*y$ 
8) $(\lambda+\mu)*x=\lambda*x+\mu*x$

Then this set R is called **linear space** and elements x,y are called **the vectors**
Suppose that $\tilde{x} ,\tilde{y} ,\tilde{z} \dots \tilde{u}$ are some vectors from linear space R.
**If the equality is true for some vector $\tilde{b}$:**
$\tilde{b}=\alpha*\tilde{x}+\beta*\tilde{y}+\gamma*\tilde{z}+\dots+x*\tilde{u}$   
for the real numbers $\alpha,\beta,\gamma,\dots,x$ then the $\tilde{b}$  is called linear combination of the vectors $\tilde{x},\tilde{y},\tilde{z},\dots,\tilde{u}$ 

If linear combination of the vectors $\tilde{x},\tilde{y},\tilde{z},\dots,\tilde{u}$  is a **null-vector** :
$\alpha*\tilde{x}+\beta*\tilde{y}+\gamma*\tilde{z}+\dots+x*\tilde{u}=0$ 

If the last equality is true in the condition when at least one of the numbers $\alpha,\beta,\gamma,\dots,\lambda$ is not equal to zero ,then  these vectors called **linearly independent(independend)** 

If this equality true is true when $\alpha=\beta=\gamma=\dots=\gamma=0$ then these vectors are called **linearly independend** 

## Paragraph 6.2 Linear transformation 
A transformationa $A$ is say to be given from the linears space.$R$ if with some given unless then vector $x\in R$ put some elements $A\tilde{x}\in R$  
The transformation $A$ is said to be a linear transformation if it satisfied following conditions:
1) $A*(x+y) = A*x + A*y$ 
2) $A*(\lambda * x)=A*\lambda*x$ 

A transformation is called **identify transformation** if the vector maps into itself.
The identify transformation is denoted by $I*\tilde{x}=\tilde{x}$ 

**A zero transformation** is $A*x=0$ 

## Paragraph 6.3 Characteristic numbers (eiger numbers) and eigen vectors (məxsusi vektorlar) 

Suppose that a linear space $R$ is given a non-zero vector $x\ne 0$ from the linear space R is said eigen vector if the equality $A*x=\lambda*x$ satsfied for all numbers $\lambda$ (real numbers) the number $\lambda$ is called, **characteristic number eigen value** of the linear transformation $A(matrix)$  
- $A*x=\lambda*x$
- $A*x-\lambda*x=0$ 
- $x*(A-\lambda*I)=0$
- $(A-\lambda*I)=0$ 

**==🔴Task 1 Find characteristic numbers and eigen vectors of the matrix:==**   
$$A= \begin{pmatrix}\
1 & 4\\
3 & 1 \end{pmatrix}$$
**==🔵Solution:==** 
$$ 
\begin{pmatrix}
a_{1,1} & a_{2,1}\\
a_{1,2} & a_{1,2}
\end{pmatrix}
- \lambda *
\begin{pmatrix}
1 & 0\\
0 & 1
\end{pmatrix}
=
\begin{pmatrix}
a_{1,1}-\lambda & a_{2,1}\\
a_{1,2} & \lambda - a_{2,2}
\end{pmatrix}
=0\\
\\
\begin{bmatrix}
1-\lambda & 4 \\
9 & 1-\lambda 
\end{bmatrix}
 = 0 \\
 \\
 (1-\lambda)^2 =36 \\
 (1-\lambda)^2 - 6^2 = 0\\
 \\
 \lambda_{1} = 7\\
 \lambda_{2} = -5
 
$$

