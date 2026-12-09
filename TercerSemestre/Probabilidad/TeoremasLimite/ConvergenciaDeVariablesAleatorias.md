#Probabilidad
#### Convergencia clásica
En general, si ${}X_{1},X_{2}\dots{}$ es una sucesión de números reales y ${}X{}$ es otro número real, entonces decimos que la sucesión ${}\{ X_{n} \}_{n\geq 1}{}$ converge a ${}x{}$ cuando ${}n{}$ tiende a infinito si 
$$
\forall\varepsilon>0\exists N:n>N\implies \lvert X_{n}-X \rvert <\varepsilon.
$$
Por ejemplo, la sucesión ${}\left\{  \frac{1}{n}  \right\}_{n\geq 1}{}$ converge a ${}0{}$ para ${}n\to \infty{}$, o también, visto como un resultado de series, la sucesión ${}\left\{  \sum_{j=1}^{n}x^{j}  \right\}_{n\geq 0}{}$ converge a ${}\frac{1}{1-x}{}$ cuando ${}n\to \infty{}$ siempre y cuando ${}\lvert x \rvert<1{}$. 

### Convergencia de variables aleatorias
En probabilidad hay varias formas de pensar sobre convergencia, y depende de la forma en la que midamos la cercanía entre sucesiones y las variables límite.

#### Convergencia puntual
Si ${}X_{1}, X_{2},\dots{}$ es una sucesión de variables aleatorias definidas sobre el mismo espacio de probabilidad ${}(\Omega, \mathcal{F}, \mathbb{P}){}$ y sea ${}X{}$ otra variable aleatoria definida en el mismo espacio. Decimos que la sucesión ${}X_{1},X_{2},\dots{}$ converge puntualmente a ${}X{}$ si para cada ${}w\in \Omega{}$ se cumple que la sucesión de números reales ${}X_{1}(w),X_{2}(w),\dots{}$ converge a ${}X(w){}$ en el sentido clásico.
##### Ejemplo:
Sea ${}\Omega=\{ \text{éxito, fracaso} \}{}$, y definamos ${}X_{n}(w)=\begin{cases}1/n, & w=\text{éxito} \\  0, & w=\text{fracaso}\end{cases}{}$. Si ${}w{}$ es un éxito, entonces ${}X_{1}(w)=1, X_{2}(w)=1 / 2, X_{3}(w)=1 / 3,\dots{}$, y entonces ${}X_{n}(w)\to 0{}$ para ${}n\to \infty{}$. De la misma forma, si ${}w{}$ es fracaso, entonces ${}X_{1}(w)=0,X_{2}(w)=0,\dots{}$, y ${}X_{n}(w)\to 0{}$ para ${}n\to \infty{}$. 
Si definimos una nueva variable aleatoria ${}X(w)=0{}$ para todo ${}w{}$, entonces podemos decir que ${}X_{n}\to X{}$ cuando ${}n\to \infty{}$.

#### Convergencia casi segura 

^1e542c

Sea ${}X_{1},X_{2},\dots{}$ una sucesión de variables aleatorias definidas en el mismo espacio de probabilidad ${}(\Omega,\mathcal{F},\mathbb{P}){}$, y sea ${}X{}$ otra variable en ese espacio. Decimos que ${}\{ X_{n} \}_{n\geq 1}{}$ converge casi seguramente (con probabilidad 1) si se cumple 
$$
\mathbb{P}(w\in \Omega :X_{n}(w)\to X(w))=1.
$$
Esto implica que puede existir un subconjunto de ${}\Omega{}$ para el cual no se cumpla la convergencia, pero este tiene probabilidad 0.

#### Convergencia en probabilidad

^e8d236

Decimos que ${}\{ X_{n} \}_{n\geq 1}{}$ converge a ${}X{}$ en probabilidad si 
$$
\lim_{ n \to \infty } \mathbb{P}(\lvert X_{n}-X \rvert > \varepsilon)=0,
$$
o bien 
$$
\lim_{ n \to \infty } \mathbb{P}(\lvert X_{n}-X \rvert \leq\varepsilon)=1
$$
para todo ${}\varepsilon>0{}$.

#### Convergencia en distribución
Decimos que la sucesión ${}\{ X_{n} \}_{n\geq 1}{}$ converge en distribución a la v.a. ${}X{}$ si 
$$
F_{Xn}(x)\to F_{X}(x),\quad\text{para }n\to \infty.
$$
Esta convergencia se denota como ${}X_{n}\xrightarrow[n\to \infty]{d}X{}$.