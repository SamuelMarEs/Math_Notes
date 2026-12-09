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