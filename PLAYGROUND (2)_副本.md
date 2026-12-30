# PLAYGROUND — Hand Computation Worked Solutions

*Matrix Theory and Application · §§1.1–4.3*

## A1 Inverses, projection and norms: Problems 01–02

Keep fractions and radicals exact. The teal numbers in each solution match the steps in the HTML walkthrough.

### 01. Invert a rank-two update

*Notes, Ex. 1*

Set $U=[u\;v]$, $u=(1,1,0)^T$, $v=(0,1,1)^T$, $C=\begin{bmatrix}2&1\\1&2\end{bmatrix}$, $M=I_3+UCU^T$ and $b=(1,2,3)^T$. Compute $M$ and $M^{-1}$ using the Sherman–Morrison–Woodbury formula. Solve $Mx=b$ and check the result.

**SOLUTION**

**01–04 Form the update.** Row two of $UC$ is $(1,1)C=(3,3)$. Add $I_3$ to $UCU^T$ to obtain $M$:

$$U=\begin{bmatrix}1&0\\1&1\\0&1\end{bmatrix},\qquad UC=\begin{bmatrix}2&1\\3&3\\1&2\end{bmatrix},\qquad UCU^T=\begin{bmatrix}2&3&1\\3&6&3\\1&3&2\end{bmatrix},\qquad M=\begin{bmatrix}3&3&1\\3&7&3\\1&3&3\end{bmatrix}.$$

**05 Form the Gram matrix.** Since $u^Tu=v^Tv=2$ and $u^Tv=1$, we have $U^TU=C$.

**06 Derive the Woodbury formula.** Let $U,V\in\mathbb{R}^{n\times k}$ and assume that $A\in\mathbb{R}^{n\times n}$ and $K=I_k+V^TA^{-1}U$ are invertible. To solve $(A+UV^T)x=b$, set $t=V^Tx\in\mathbb{R}^k$. Then

$$Ax=b-Ut\implies x=A^{-1}b-A^{-1}Ut\implies t=V^TA^{-1}b-V^TA^{-1}Ut.$$

Thus $Kt=V^TA^{-1}b$. Substitute $t=K^{-1}V^TA^{-1}b$ into $x$ to get $x=(A^{-1}-A^{-1}UK^{-1}V^TA^{-1})b$. This holds for every $b$, so the matrix multiplying $b$ is the inverse:

$$(A+UV^T)^{-1}=A^{-1}-A^{-1}U(I_k+V^TA^{-1}U)^{-1}V^TA^{-1}.$$

Here $A=I_3$ and $V^T=CU^T$, so $UV^T=UCU^T$. Since $I_3^{-1}=I_3$, substitution gives

$$M^{-1}=I_3-U\underbrace{(I_2+CU^TU)^{-1}}_{K^{-1}}CU^T=I_3-UK^{-1}CU^T.$$

**07–08 Invert the smaller matrix.** Since $U^TU=C$, only a $2\times2$ inverse is needed. Here $\det K=36-16=20$:

$$K=I_2+CU^TU=I_2+C^2=\begin{bmatrix}6&4\\4&6\end{bmatrix},\qquad K^{-1}C=\frac{1}{20}\begin{bmatrix}6&-4\\-4&6\end{bmatrix}C=\frac{1}{10}\begin{bmatrix}4&-1\\-1&4\end{bmatrix}.$$

**09–10 Subtract the correction.** Write $R=UK^{-1}CU^T$. Its middle entry is $(3+3)/10$. Thus

$$10R=\begin{bmatrix}4&3&-1\\3&6&3\\-1&3&4\end{bmatrix},\qquad M^{-1}=\frac{10I_3-10R}{10}=\frac{1}{10}\begin{bmatrix}6&-3&1\\-3&4&-3\\1&-3&6\end{bmatrix}.$$

**11–14 Solve and check.** The rows give $10x=(6-6+3,\,-3+8-9,\,1-6+18)^T=(3,-4,13)^T$. Hence $x=(3,-4,13)^T/10$ and $10Mx=(9-12+13,\,9-28+39,\,3-12+39)^T=10b$.

### 02. A triangular inverse from four powers

*Notes, Ex. 2*

Let $L$ be the $4\times4$ matrix with ones on the diagonal, $-1$ everywhere below it and zeros above it. Set $N=I_4-L$. Use powers of $N$ to compute $L^{-1}$ and $\lVert L^{-1}\rVert_F$. Explain the entry $(4,1)$.

**SOLUTION**

**01–04 Compute the powers.** Each factor of $N$ requires a strict decrease of the index. At $(4,1)$ the intermediate index can be $2$ or $3$, so $(N^2)_{41}=1+1=2$. Four strict decreases are impossible.

$$N=\begin{bmatrix}0&0&0&0\\1&0&0&0\\1&1&0&0\\1&1&1&0\end{bmatrix},\qquad N^2=\begin{bmatrix}0&0&0&0\\0&0&0&0\\1&0&0&0\\2&1&0&0\end{bmatrix},\qquad N^3=\begin{bmatrix}0&0&0&0\\0&0&0&0\\0&0&0&0\\1&0&0&0\end{bmatrix},\qquad N^4=0.$$

**05–07 Add the paths.** Since $(I-N)(I+N+N^2+N^3)=I-N^4=I$,

$$L^{-1}=I+N+N^2+N^3=\begin{bmatrix}1&0&0&0\\1&1&0&0\\2&1&1&0\\4&2&1&1\end{bmatrix},\qquad (L^{-1})_{41}=0+1+2+1=4.$$

The four paths are $4\to1$, $4\to2\to1$, $4\to3\to1$ and $4\to3\to2\to1$.

**08–09 Check the norm and inverse.** The squared entries sum to $4+3+2\cdot2^2+4^2=31$, so $\lVert L^{-1}\rVert_F=\sqrt{31}$. As a check, $(LL^{-1})_{41}=-1-1-2+4=0$.

**Worked examples.** Problems 01–04 and 12 draw on *Matrix Computations: Notes with Worked Examples*.

## A1 Inverses, projection and norms: Problems 03–04

Use perpendicularity to find a closest point. For Hölder, test cancellation and proportionality separately.

### 03. Projection and the Cauchy–Schwarz gap

*Notes, Ex. 4*

Take $x=(3,1)^T$ and $y=(1,1)^T$. Compute the orthogonal projector $P$ onto $\operatorname{span}\{y\}$, the closest point $Px$ and the distance to the line. Compare $\lVert x\rVert_2^2\lVert y\rVert_2^2-(x^Ty)^2$ with $\lVert y\rVert_2^2\lVert x-Px\rVert_2^2$. Is the Cauchy–Schwarz inequality strict?

**SOLUTION**

**01–02 Find the perpendicular foot.** Any point on the line has the form $ty=(t,t)^T$. For the residual to be perpendicular to the line we need

$$y^T(x-ty)=(3-t)+(1-t)=4-2t=0,\qquad\text{so }t=2.$$

**03–04 Turn the coefficient into a matrix.** For any input $z$, solve $y^Tz-ty^Ty=0$. The coefficient is $t=y^Tz/(y^Ty)$; the point is that coefficient times $y$:

$$Pz=ty=y\frac{y^Tz}{y^Ty}=\left(\frac{yy^T}{y^Ty}\right)z,\qquad P=\frac{1}{2}\begin{bmatrix}1&1\\1&1\end{bmatrix}.$$

Both coordinates of $Px$ equal $(3+1)/2=2$. Hence $r=x-Px=(1,-1)^T$ and $y^Tr=1-1=0$.

**05 Prove minimality.** For every real $t$, write $x-ty=r+(2-t)y$. Expanding gives

$$\lVert x-ty\rVert_2^2=\lVert r\rVert_2^2+2(2-t)\underbrace{y^Tr}_{0}+(2-t)^2\lVert y\rVert_2^2=2+2(t-2)^2.$$

Only $t=2$ minimizes this expression. The closest point is $(2,2)^T$, at distance $\sqrt{2}$.

**06 Measure the gap.** Since $\lVert x\rVert_2^2=10$, $\lVert y\rVert_2^2=2$ and $x^Ty=4$,

$$\lVert x\rVert_2^2\lVert y\rVert_2^2-(x^Ty)^2=10\cdot2-4^2=4=2\cdot2=\lVert y\rVert_2^2\lVert r\rVert_2^2.$$

The gap is positive, so Cauchy–Schwarz is strict: $\lvert x^Ty\rvert=4<\sqrt{20}=\lVert x\rVert_2\lVert y\rVert_2$.

### 04. When does Hölder give equality?

*Notes, Ex. 5*

Use $p=3$, $q=3/2$ and $x=(1,-2,2)^T$. For each of $v=(1,-4,4)^T$, $(1,4,4)^T$ and $(1,-1,1)^T$, evaluate

$$\lvert x^Tv\rvert\le\sum_i\lvert x_iv_i\rvert\le\lVert x\rVert_3\lVert v\rVert_{3/2}.$$

Identify which inequality, if any, is strict. Compare the last pair of numbers without decimals.

**SOLUTION**

**01–02 Compute the common factor.** Since $1/3+2/3=1$, the exponents are conjugate. We have $\lVert x\rVert_3=(1+8+8)^{1/3}=\sqrt[3]{17}$ and $\lVert v\rVert_{3/2}=\bigl(\sum_i\lvert v_i\rvert^{3/2}\bigr)^{2/3}$.

**03–05 Track cancellation.** The first two choices have the same absolute powers $(1,8,8)$, so both products of norms are $17^{1/3}17^{2/3}=17$. Only the second dot product has cancellation.

| $v^T$ | $(x_iv_i)_i$ | $\lvert x^Tv\rvert$ | $\sum_i\lvert x_iv_i\rvert$ | $\lVert x\rVert_3\lVert v\rVert_{3/2}$ |
|---|---|---|---|---|
| $(1,-4,4)$ | $(1,8,8)$ | $17=$ | $17=$ | $17$ |
| $(1,4,4)$ | $(1,-8,8)$ | $1<$ | $17=$ | $17$ |
| $(1,-1,1)$ | $(1,2,2)$ | $5=$ | $5<$ | $\sqrt[3]{153}$ |

**06–07 Compare cubes.** In the third row the sums are both $1+2+2=5$, but the product of norms is $17^{1/3}3^{2/3}=\sqrt[3]{153}$. Cubing preserves order: $5^3=125<153$.

**08 Separate the equality tests.** The first inequality is an equality exactly when all nonzero products $x_iv_i$ have the same sign. For these nonzero vectors, the second is an equality exactly when $(\lvert x_i\rvert^3)_i$ and $(\lvert v_i\rvert^{3/2})_i$ are proportional. In the last row $(1,8,8)$ and $(1,1,1)$ fail this test.

**Connections.** Problem 20 proves why a nonzero orthogonal projector has norm $1$. Problem 19 uses Cauchy–Schwarz to find the largest possible bilinear quotient.

## A2 SVD and LU factorization: Problems 05–06

Order singular values from largest to smallest. For each positive $\sigma_i$, compute $u_i=Av_i/\sigma_i$.

### 05. Complete a rectangular SVD

*SVD / §2.4*

Compute a full SVD $A=U\Sigma V^T$ with $U$ of size $3\times3$ for

$$A=\begin{bmatrix}3&1\\1&3\\0&0\end{bmatrix}.$$

Find $\lVert A\rVert_2$, $\lVert A\rVert_F$ and a unit vector in the left null space. Does $A$ have a nonzero right null vector?

**SOLUTION**

**01–03 Form the Gram matrix.** Both columns have squared length $3^2+1^2=10$. Their dot product is $3\cdot1+1\cdot3=6$:

$$G=A^TA=\begin{bmatrix}10&6\\6&10\end{bmatrix},\qquad \det(G-\lambda I)=(10-\lambda)^2-36=0\implies\lambda_1=16,\quad\lambda_2=4.$$

**04–07 Normalize the eigenvectors.** For $v=(s,t)^T$, the first row gives $-6s+6t=0$ at $16$ and $6s+6t=0$ at $4$. Thus $v_1=(1,1)^T/\sqrt{2}$, $v_2=(1,-1)^T/\sqrt{2}$. With $V=[v_1\;v_2]$, $V^TGV=\operatorname{diag}(16,4)$, so $\sigma_1=4$, $\sigma_2=2$.

**08–11 Build the left basis.** Divide $Av_1=(4,4,0)^T/\sqrt{2}$ by $4$ and $Av_2=(2,-2,0)^T/\sqrt{2}$ by $2$. The unit vector $u_3=e_3$ is perpendicular to both. The full factors are

$$U=\frac{1}{\sqrt{2}}\begin{bmatrix}1&1&0\\1&-1&0\\0&0&\sqrt{2}\end{bmatrix},\qquad \Sigma=\begin{bmatrix}4&0\\0&2\\0&0\end{bmatrix},\qquad V=\frac{1}{\sqrt{2}}\begin{bmatrix}1&1\\1&-1\end{bmatrix},\qquad A=U\Sigma V^T.$$

**12–13 Interpret the factors.** For $x=\cos\theta\,v_1+\sin\theta\,v_2$, $Ax=4\cos\theta\,u_1+2\sin\theta\,u_2$. The ellipse has semiaxes $4$ and $2$. In $A=4u_1v_1^T+2u_2v_2^T$, the first row is $(2+1,2-1)=(3,1)$.

**14–15 Check the null spaces and norms.** Both singular values are positive, so $\ker A=\{0\}$. Since $A^Te_3=0$ and $3-2=1$, $\ker A^T=\operatorname{span}\{e_3\}$. Finally, $\lVert A\rVert_2=4$ and $\lVert A\rVert_F=\sqrt{4^2+2^2}=2\sqrt{5}$.

### 06. Rank-one approximation of a shear

*SVD / HW3, P2.4.6 (adapted)*

Consider the shear matrix

$$A=\begin{bmatrix}1&3/2\\0&1\end{bmatrix}.$$

Diagonalize $A^TA$ by hand, construct a full SVD of $A$, and find a nearest rank-one matrix $B$ in the Frobenius norm. Check the distance using the entries of $A-B$.

**SOLUTION**

**01–04 Find the spectrum.** The columns give $g_{11}=1$, $g_{12}=g_{21}=3/2$ and $g_{22}=9/4+1=13/4$. The trace is $17/4$ and the determinant is $13/4-9/4=1$. Thus

$$G=A^TA=\begin{bmatrix}1&3/2\\3/2&13/4\end{bmatrix},\qquad \det(\lambda I-G)=\lambda^2-\frac{17}{4}\lambda+1=(\lambda-4)\left(\lambda-\frac{1}{4}\right).$$

**05–08 Find the right directions.** At $\lambda=4$, $-3s+\frac{3}{2}t=0$ gives $t=2s$. At $\lambda=1/4$, $\frac{3}{4}s+\frac{3}{2}t=0$ gives $s=-2t$. Normalize to get the columns of $V$. Then $V^TGV=\operatorname{diag}(4,1/4)$, so the stretches are $2$ and $1/2$.

**09–11 Complete the SVD.** Divide $Av_1=(4,2)^T/\sqrt{5}$ by $2$ and $Av_2=(-1/2,1)^T/\sqrt{5}$ by $1/2$:

$$V=\frac{1}{\sqrt{5}}\begin{bmatrix}1&-2\\2&1\end{bmatrix},\qquad U=\frac{1}{\sqrt{5}}\begin{bmatrix}2&-1\\1&2\end{bmatrix},\qquad \Sigma=\operatorname{diag}\left(2,\frac{1}{2}\right),\qquad A=U\Sigma V^T=2u_1v_1^T+\frac{1}{2}u_2v_2^T.$$

**12–14 Discard the short axis.** For $x=\cos\theta\,v_1+\sin\theta\,v_2$, $Ax=2\cos\theta\,u_1+\frac{1}{2}\sin\theta\,u_2$. By Eckart–Young, a nearest rank-one matrix is $B=2u_1v_1^T$. Its image of the unit circle is the segment $Bx=2\cos\theta\,u_1$. In particular, $Bv_2=0$ even though $Av_2=\frac{1}{2}u_2$.

**15–17 Check the scale.** Write $R=A-B=\frac{1}{2}u_2v_2^T$. The entries being squared below are those of $10R$:

$$B=\frac{2}{5}\begin{bmatrix}2&4\\1&2\end{bmatrix},\qquad 10R=\begin{bmatrix}10-8&15-16\\0-4&10-8\end{bmatrix}=\begin{bmatrix}2&-1\\-4&2\end{bmatrix},\qquad \lVert R\rVert_F=\frac{\sqrt{4+1+16+4}}{10}=\frac{1}{2}.$$

**Check the axes.** $Av_i=\sigma_i u_i$. The semiaxis lengths are the singular values, not their squares.

## A2 SVD and LU factorization: Problems 07–08

Take $L$ unit lower triangular. Record the row order as you eliminate.

### 07. LU without row exchanges

*LU / §3.2*

Factor $A=LU$ without row exchanges. Compute all three leading principal determinants from the pivots. Then solve $Ax=b$ by two triangular solves.

$$A=\begin{bmatrix}2&1&1\\4&5&0\\2&4&3\end{bmatrix},\qquad b=(3,14,7)^T.$$

**SOLUTION**

**01–04 Eliminate.** With pivot $2$, subtract $2R_1$ from $R_2$ and $R_1$ from $R_3$, giving $(0,3,-2)$ and $(0,3,2)$. Now $\ell_{32}=3/3=1$, so $R_3-R_2=(0,0,2-(-2))$. Store the multipliers in $L$:

$$L=\begin{bmatrix}1&0&0\\2&1&0\\1&1&1\end{bmatrix},\qquad U=\begin{bmatrix}2&1&1\\0&3&-2\\0&0&4\end{bmatrix}.$$

**05 Leading determinants.** Each leading block of $L$ has determinant $1$. Thus $\Delta_1=2$, $\Delta_2=2\cdot3=6$ and $\Delta_3=2\cdot3\cdot4=24$.

**06–08 Solve forward.** Each row of $Ly=b$ has a unit diagonal entry. Subtract the known terms:

$$y_1=3,\qquad y_2=14-2y_1=8,\qquad y_3=7-y_1-y_2=-4.$$

**09–12 Solve backward and check.** Substitute $y=(3,8,-4)^T$ into $Ux=y$. Work from row three up:

$$x_3=-4/4=-1,\qquad x_2=(8+2x_3)/3=2,\qquad x_1=(3-x_2-x_3)/2=1.$$

Hence $x=(1,2,-1)^T$ and $Ax=(2+2-1,\,4+10,\,2+8-3)^T=b$.

### 08. Two row swaps in a banded matrix

*Partial pivoting / §3.4*

Use partial pivoting to find $PA=LU$. Record both row swaps. Where does the first nonzero multiplier end up in $L$? Find the upper bandwidth of $U$ and compare it with that of $A$.

$$A=\begin{bmatrix}1&4&0\\2&3&5\\0&6&7\end{bmatrix}.$$

**SOLUTION**

**01–04 First pivot.** The largest magnitude in column one is $2$. Swap $R_1,R_2$; the multipliers are $1/2,0$. Then $R_2\leftarrow R_2-\frac{1}{2}R_1=(0,5/2,-5/2)$.

**05–07 Carry the multiplier.** Since $6>5/2$, swap $R_2,R_3$. The row order is now $(2,3,1)$. In $L$, swap only the completed column entries: $(\ell_{21},\ell_{31})$ changes from $(1/2,0)$ to $(0,1/2)$.

**08–09 Finish.** $\ell_{32}=(5/2)/6=5/12$ and $u_{33}=-5/2-7(5/12)=-65/12$. Thus

$$P=\begin{bmatrix}0&1&0\\0&0&1\\1&0&0\end{bmatrix},\qquad L=\begin{bmatrix}1&0&0\\0&1&0\\1/2&5/12&1\end{bmatrix},\qquad U=\begin{bmatrix}2&3&5\\0&6&7\\0&0&-65/12\end{bmatrix}.$$

**10–11 Check.** Row 3 of $LU$ is $(1,3/2+5/2,5/2+35/12-65/12)=(1,4,0)$, as in $PA$. The upper bandwidth $\max(\{0\}\cup\{j-i:a_{ij}\ne0\})$ rises from $1$ in $A$ to $2$ in $U$ since $u_{13}=5$.

**Pivoting.** A row exchange also moves the multipliers already recorded in $L$. A column exchange changes the order of the unknowns, as in Problem 09.

## A2 SVD and LU factorization: Problem 09

Keep the row order and column order separate when solving the permuted system.

### 09. Column swaps and variable order

*Complete pivoting / §3.4*

Use complete pivoting to obtain $PAQ = LU$. At each step choose the largest magnitude in the active submatrix. Solve $Ax = b$ and give the solution in the original variable order.

$$A = \begin{bmatrix} 1 & 5 & 3 \\ -2 & 2 & 6 \\ 4 & 1 & -3 \end{bmatrix}, \qquad b = (2, 8, -3)^T.$$

**SOLUTION**

**01–03 Move the largest entry.** The largest magnitude in $A$ is $6$ at $(2,3)$. Swap rows 1 and 2, then columns 1 and 3. The row permutation $P$ acts on the left and the column permutation $Q$ acts on the right:

$$P = \begin{bmatrix} 0 & 1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix}, \qquad Q = \begin{bmatrix} 0 & 0 & 1 \\ 0 & 1 & 0 \\ 1 & 0 & 0 \end{bmatrix}, \qquad PAQ = \begin{bmatrix} 6 & 2 & -2 \\ 3 & 5 & 1 \\ -3 & 1 & 4 \end{bmatrix}.$$

The row swap changes $b$ to $Pb = (8, 2, -3)^T$. The column swap changes the unknown order to $z = Q^T x = (x_3, x_2, x_1)^T$. The augmented system before elimination is therefore

$$\left[\,PAQ \mid Pb\,\right] = \left[\begin{array}{ccc|c} 6 & 2 & -2 & 8 \\ 3 & 5 & 1 & 2 \\ -3 & 1 & 4 & -3 \end{array}\right], \qquad PAQ \begin{bmatrix} x_3 \\ x_2 \\ x_1 \end{bmatrix} = Pb.$$

**04–07 Eliminate and search again.** In the first column the multipliers have opposite signs:

$$\ell_{21} = \frac{3}{6} = \frac{1}{2}, \quad R_2 \leftarrow R_2 - \frac{1}{2}R_1 = (0,4,2), \qquad \ell_{31} = -\frac{3}{6} = -\frac{1}{2}, \quad R_3 \leftarrow R_3 + \frac{1}{2}R_1 = (0,2,3).$$

The largest magnitude in the remaining block $\begin{bmatrix} 4 & 2 \\ 2 & 3 \end{bmatrix}$ is already in the pivot position. Thus $\ell_{32} = 2/4 = 1/2$ and $u_{33} = 3 - \frac{1}{2}(2) = 2$. The factors are

$$L = \begin{bmatrix} 1 & 0 & 0 \\ 1/2 & 1 & 0 \\ -1/2 & 1/2 & 1 \end{bmatrix}, \qquad U = \begin{bmatrix} 6 & 2 & -2 \\ 0 & 4 & 2 \\ 0 & 0 & 2 \end{bmatrix}, \qquad LU = PAQ.$$

**08–10 Forward substitution.** Solve $Ly = Pb$ from the top. Row three is $-\frac{1}{2}y_1 + \frac{1}{2}y_2 + y_3 = -3$:

$$y_1 = 8, \qquad y_2 = 2 - \frac{1}{2}(8) = -2, \qquad y_3 = -3 + \frac{1}{2}(8) - \frac{1}{2}(-2) = 2.$$

**11–13 Back substitution.** Solve $Uz = y$ from the bottom. In row one, $6z_1 + 2z_2 - 2z_3 = 8$:

$$z_3 = 2/2 = 1, \qquad z_2 = \frac{-2 - 2(1)}{4} = -1, \qquad z_1 = \frac{8 - 2(-1) + 2(1)}{6} = 2.$$

**14–15 Restore the original variables.** The solves give $PAQz = Pb$. Cancel $P$ to get $A(Qz) = b$. Thus $z = (2, -1, 1)^T$ is in the swapped order and $x = Qz = (1, -1, 2)^T$ is the solution. Substituting each vector into the original equations shows why the distinction matters:

$$Az = \begin{bmatrix} 2 - 5 + 3 \\ -4 - 2 + 6 \\ 8 - 1 - 3 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \\ 4 \end{bmatrix} \ne b, \qquad Ax = \begin{bmatrix} 1 - 5 + 6 \\ -2 - 2 + 12 \\ 4 - 1 - 6 \end{bmatrix} = \begin{bmatrix} 2 \\ 8 \\ -3 \end{bmatrix} = b.$$

**Check the order.** Left multiplication by $P$ reorders equations. Right multiplication by $Q$ reorders variables. From $PAQ = LU$, solve $Ly = Pb$, then $Uz = y$, and finally set $x = Qz$.

## A3 $LDL^T$ and Cholesky: Problem 10

Use unit lower triangular $L$, diagonal $D$ and lower triangular $G$ with positive diagonal.

### 10. A dense symmetric system

*$LDL^T$ / §4.1*

Compute $A = LDL^T$ without using square roots. Show the three pivots and multipliers, find $\det A$, obtain the Cholesky factor from $L, D$ and solve $Ax = b$ by writing out $z$, $y$ and $x$ in $Lz = b$, $Dy = z$, $L^T x = y$.

$$A = \begin{bmatrix} 2 & 4 & -2 \\ 4 & 11 & -1 \\ -2 & -1 & 6 \end{bmatrix}, \qquad b = (-6, -9, 11)^T.$$

**SOLUTION**

**01–03 Form the trailing block.** With $L$ unit lower triangular, $d_1 = a_{11} = 2$. Divide the entries below it by this pivot: $\ell_{21} = 4/2 = 2$ and $\ell_{31} = -2/2 = -1$. Subtract the contribution of column one from the trailing block:

$$S = \begin{bmatrix} 11 & -1 \\ -1 & 6 \end{bmatrix} - 2\begin{bmatrix} 2 \\ -1 \end{bmatrix}\begin{bmatrix} 2 & -1 \end{bmatrix} = \begin{bmatrix} 11 - 8 & -1 + 4 \\ -1 + 4 & 6 - 2 \end{bmatrix} = \begin{bmatrix} 3 & 3 \\ 3 & 4 \end{bmatrix}.$$

**04–06 Read the remaining pivots.** Number the rows and columns of $S$ locally, starting at 1. Its first row corresponds to row 2 of $A$. Thus

$$d_2 = s_{11} = 3, \qquad \ell_{32} = s_{21}/d_2 = 3/3 = 1, \qquad d_3 = s_{22} - d_2\ell_{32}^2 = 4 - 3(1)^2 = 1.$$

The two unit triangular factors have determinant 1, so the pivots give the determinant:

$$L = \begin{bmatrix} 1 & 0 & 0 \\ 2 & 1 & 0 \\ -1 & 1 & 1 \end{bmatrix}, \qquad D = \operatorname{diag}(2, 3, 1), \qquad \det A = \det D = 2 \cdot 3 \cdot 1 = 6.$$

**07 Recover the Cholesky factor.** All pivots are positive. Scale column $j$ of $L$ by $\sqrt{d_j}$:

$$G = LD^{1/2} = \begin{bmatrix} \sqrt{2} & 0 & 0 \\ 2\sqrt{2} & \sqrt{3} & 0 \\ -\sqrt{2} & \sqrt{3} & 1 \end{bmatrix}, \qquad GG^T = LD^{1/2}D^{1/2}L^T = LDL^T = A.$$

To check the product, use row dot products. The off-diagonal entry in position $(2,3)$ is $-4 + 3 = -1$:

$$GG^T = \begin{bmatrix} 2 & 4 & -2 \\ 4 & 8 + 3 & -4 + 3 \\ -2 & -4 + 3 & 2 + 3 + 1 \end{bmatrix} = \begin{bmatrix} 2 & 4 & -2 \\ 4 & 11 & -1 \\ -2 & -1 & 6 \end{bmatrix} = A.$$

**08–11 Solve forward and scale.** First solve $Lz = b$, then divide each entry of $z$ by its pivot in $Dy = z$:

$$\begin{aligned}
z_1 &= -6, & z_2 &= -9 - 2(-6) = 3, & z_3 &= 11 - (-1)(-6) - 3 = 2, \\
y_1 &= -6/2 = -3, & y_2 &= 3/3 = 1, & y_3 &= 2/1 = 2.
\end{aligned}$$

**12–15 Solve backward and check.** Read $L^T x = y$ from the last row to the first. The equations are $x_3 = 2$, $x_2 + x_3 = 1$ and $x_1 + 2x_2 - x_3 = -3$. Therefore

$$x_3 = 2, \qquad x_2 = 1 - 2 = -1, \qquad x_1 = -3 - 2(-1) - (-1)(2) = 1.$$

Thus $x = (1, -1, 2)^T$ and $Ax = (2 - 4 - 4, 4 - 11 - 2, -2 + 1 + 12)^T = (-6, -9, 11)^T = b$.

**Two factorizations.** $L$ has unit diagonal, whereas $G$ has diagonal $(\sqrt{2}, \sqrt{3}, 1)$. As a check, $(\det G)^2 = (\sqrt{2}\sqrt{3})^2 = 6 = \det A$.

## A3 $LDL^T$ and Cholesky: Problem 11

Use the subdiagonal and diagonal equations to derive the recurrence before counting operations.

### 11. A tridiagonal system in three passes

*$LDL^T$ / §4.3.6*

Factor the tridiagonal matrix $T = LDL^T$. Write the factors in matrix form, solve $Tx = b$ by three passes and verify your answer. Count the flops for the standard tridiagonal recurrences, including the solves. Count $+, -, \times, /$ once each, without simplifying special values. Exclude the check.

$$T = \begin{bmatrix} 2 & -1 & 0 & 0 \\ -1 & 2 & -1 & 0 \\ 0 & -1 & 2 & -1 \\ 0 & 0 & -1 & 2 \end{bmatrix}, \qquad b = (1, 0, 0, 1)^T.$$

**SOLUTION**

**01–04 Match the bands.** Let $L$ be unit lower bidiagonal with $\ell_i = L_{i+1,i}$. Matching $LDL^T$ to $T$ gives $d_1 = 2$, $e_i = T_{i+1,i} = -1 = \ell_i d_i$ and $2 = d_{i+1} + d_i\ell_i^2 = d_{i+1} + e_i\ell_i$. Thus

| $i$ | $1$ | $2$ | $3$ |
|:---:|:---:|:---:|:---:|
| $\ell_i = e_i/d_i$ | $-1/2$ | $-1/(3/2) = -2/3$ | $-1/(4/3) = -3/4$ |
| $d_{i+1} = 2 - e_i\ell_i$ | $2 - 1/2 = 3/2$ | $2 - 2/3 = 4/3$ | $2 - 3/4 = 5/4$ |

**05 Write the factors.** The multipliers fill one subdiagonal and the pivots fill $D$:

$$T = \underbrace{\begin{bmatrix} 1 & 0 & 0 & 0 \\ -1/2 & 1 & 0 & 0 \\ 0 & -2/3 & 1 & 0 \\ 0 & 0 & -3/4 & 1 \end{bmatrix}}_{L} \underbrace{\begin{bmatrix} 2 & 0 & 0 & 0 \\ 0 & 3/2 & 0 & 0 \\ 0 & 0 & 4/3 & 0 \\ 0 & 0 & 0 & 5/4 \end{bmatrix}}_{D} \underbrace{\begin{bmatrix} 1 & -1/2 & 0 & 0 \\ 0 & 1 & -2/3 & 0 \\ 0 & 0 & 1 & -3/4 \\ 0 & 0 & 0 & 1 \end{bmatrix}}_{L^T}.$$

**06–09 Forward pass.** In $Lz = b$, use $z_{i+1} = b_{i+1} - \ell_i z_i$:

$$z_1 = 1, \qquad z_2 = 0 + \frac{1}{2}(1) = \frac{1}{2}, \qquad z_3 = \frac{2}{3} \cdot \frac{1}{2} = \frac{1}{3}, \qquad z_4 = 1 + \frac{3}{4} \cdot \frac{1}{3} = \frac{5}{4}.$$

**10 Diagonal pass.** Solve $Dy = z$ by dividing $z_i$ by $d_i$ for each $i$:

$$y = \left(\frac{1}{2}, \frac{1/2}{3/2}, \frac{1/3}{4/3}, \frac{5/4}{5/4}\right)^T = \left(\frac{1}{2}, \frac{1}{3}, \frac{1}{4}, 1\right)^T.$$

**11–14 Backward pass.** In $L^T x = y$, use $x_i = y_i - \ell_i x_{i+1}$ in reverse order:

$$x_4 = 1, \qquad x_3 = \frac{1}{4} + \frac{3}{4} = 1, \qquad x_2 = \frac{1}{3} + \frac{2}{3} = 1, \qquad x_1 = \frac{1}{2} + \frac{1}{2} = 1.$$

**15–16 Check and count.** The row sums give $Tx = (2 - 1, -1 + 2 - 1, -1 + 2 - 1, 2 - 1)^T = b$. Each pivot update costs one division, a product and a subtraction. Each triangular pass uses $n - 1$ multiply–subtract pairs. Scaling costs $n$ divisions. Excluding the check gives

$$\underbrace{3(n - 1)}_{\text{factor}} + \underbrace{2(n - 1)}_{\text{forward}} + \underbrace{n}_{\text{scale}} + \underbrace{2(n - 1)}_{\text{backward}} = 8n - 7, \qquad n = 4:\quad 9 + 6 + 4 + 6 = 25.$$

### Why the diagonal stays positive

The four pivots are $2, 3/2, 4/3, 5/4$. Their product telescopes to $\det T = 5$. A check independent of the factorization is

$$v^T T v = v_1^2 + v_4^2 + \sum_{i=1}^{3}(v_i - v_{i+1})^2.$$

All five squares vanish simultaneously only when $v = 0$. This explains why the algorithm can proceed without pivoting.

**Compare with Problem 10.** The tridiagonal structure leaves only one multiplier in each column below the diagonal. This is why the operation count grows linearly in $n$.

## A3 $LDL^T$ and Cholesky: Problems 12–13

Compute the Cholesky factor $G$ one column at a time, taking the positive square root at each diagonal entry.

### 12. A quadratic form and its symmetric part

*Cholesky / Notes, Ex. 3*

Let $A = \begin{bmatrix} 4 & 3 \\ 1 & 5 \end{bmatrix}$ and $f(z) = \frac{1}{2}\sqrt{z^T A z}$. Compute $S = (A + A^T)/2$ and its Cholesky factor $G$. Use $G$ to decide whether $f$ is a norm. Evaluate $f(e_1)$, $f(e_2)$ and $f(e_1 + e_2)$ and compare the last with the sum of the first two.

**SOLUTION**

**01–04 Factor the symmetric part.** For $z = (s,t)^T$ the cross terms give $3st + st = 4st$, so $z^T A z = 4s^2 + 4st + 5t^2 = z^T S z$. Averaging the off-diagonal entries gives $(3 + 1)/2 = 2$. Thus

$$S = \begin{bmatrix} 4 & 2 \\ 2 & 5 \end{bmatrix}, \qquad g_{11} = \sqrt{4} = 2, \qquad g_{21} = 2/2 = 1, \qquad g_{22} = \sqrt{5 - 1^2} = 2, \qquad G = \begin{bmatrix} 2 & 0 \\ 1 & 2 \end{bmatrix}.$$

**05–06 Recognize a norm.** Since $S = GG^T$, $f(z) = \frac{1}{2}\lVert G^T z\rVert_2$ with $G^T z = (2s + t, 2t)^T$. As $\det G^T = 4$, only zero has length zero. Linearity and the Euclidean norm give absolute homogeneity and the triangle inequality. Thus $f$ is a norm.

**07–10 Compare lengths.** Take half the lengths of $(2,0)^T$, $(1,2)^T$ and their sum $(3,2)^T$:

$$f(e_1) = 1, \qquad f(e_2) = \frac{\sqrt{5}}{2}, \qquad f(e_1 + e_2) = \frac{\sqrt{13}}{2} < 1 + \frac{\sqrt{5}}{2}.$$

Doubling and squaring the two positive sides gives $13 < 9 + 4\sqrt{5} = (2 + \sqrt{5})^2$.

### 13. Cholesky by columns and two solves

*Cholesky / §4.2*

Compute $A = GG^T$ by columns. Show the update of the second column, including the entry below its diagonal. Solve $Gy = b$ and $G^T x = y$. Check the solution directly.

$$A = \begin{bmatrix} 4 & 2 & 4 \\ 2 & 5 & 0 \\ 4 & 0 & 6 \end{bmatrix}, \qquad b = (10, -3, 16)^T.$$

**SOLUTION**

**01–02 First column.** $g_{11} = \sqrt{4} = 2$, $g_{21} = 2/2 = 1$ and $g_{31} = 4/2 = 2$.

**03–05 Second column.** The first column contributes $g_{21}(g_{21}, g_{31})^T$ to rows 2, 3 of column 2. Subtract this vector, using local indices: $w_1$ corresponds to row 2 of $A$ and $w_2$ to row 3.

$$w = \begin{bmatrix} 5 \\ 0 \end{bmatrix} - 1\begin{bmatrix} 1 \\ 2 \end{bmatrix} = \begin{bmatrix} 4 \\ -2 \end{bmatrix}, \qquad g_{22} = \sqrt{w_1} = 2, \qquad g_{32} = w_2/g_{22} = -1.$$

**06–07 Finish.** $g_{33}^2 = 6 - 2^2 - (-1)^2 = 1$, so $g_{33} = 1$. The negative entry restores the original zero: $(GG^T)_{32} = 2(1) + (-1)(2) + 1(0) = 0$.

**08–10 Solve forward.** With $Gy = b$,

$$G = \begin{bmatrix} 2 & 0 & 0 \\ 1 & 2 & 0 \\ 2 & -1 & 1 \end{bmatrix}, \qquad y = \begin{bmatrix} 10/2 \\ (-3 - 5)/2 \\ 16 - 2(5) - (-1)(-4) \end{bmatrix} = \begin{bmatrix} 5 \\ -4 \\ 2 \end{bmatrix}.$$

**11–14 Solve backward and check.** In $G^T x = y$, $x_3 = 2$, $x_2 = (-4 + 2)/2 = -1$ and $x_1 = (5 + 1 - 4)/2 = 1$. Thus $x = (1, -1, 2)^T$, and $Ax = (4 - 2 + 8, 2 - 5, 4 + 12)^T = (10, -3, 16)^T = b$.

**Local indexing.** Problem 10 works with a $2 \times 2$ block and Problem 13 with a two-entry column. In both cases, local index 1 refers to row 2 of the original matrix.

## B1 Kronecker products and inverses: Problems 14–15

Use the standard basis and column stacking. Keep track of which index varies fastest.

### 14. Kronecker products of permutations

*HW1 / P1.3.5*

Show that if $B$ and $C$ are each permutation matrices, then $B\otimes C$ is also a permutation matrix.

**PROOF**

**01–02 Label the columns.** Let $B$ and $C$ have orders $m$ and $n$. For the standard bases $e_i$ and $f_j$, write $Be_i=e_{\sigma(i)}$ and $Cf_j=f_{\tau(j)}$, where $\sigma$ and $\tau$ are permutations. The vector $g_{ij}=e_i\otimes f_j$ has a single $1$ in position $(i-1)n+j$: block $i$, entry $j$. These vectors exhaust the standard basis of $\mathbb{R}^{mn}$.

**03–04 Follow the two indices.** Block $(r,i)$ of $B\otimes C$ is $b_{ri}C$. In column $(i,j)$, the entry in row $(r,s)$ is $b_{ri}c_{sj}$. It equals $1$ exactly when $r=\sigma(i)$ and $s=\tau(j)$, and is zero otherwise. Thus

$$(B\otimes C)g_{ij}=(Be_i)\otimes(Cf_j)=g_{\sigma(i),\tau(j)}.$$

**05–06 Reverse the map.** Every row $(r,s)$ receives its $1$ from the unique column $(\sigma^{-1}(r),\tau^{-1}(s))$. There is exactly one $1$ in each row and column, proving the claim. For example, if $B$ swaps $1,2$ and $C$ cycles $1\to2\to3\to1$, the block structure makes the six columns easy to trace:

$$B=\begin{bmatrix}0&1\\1&0\end{bmatrix},\qquad C=\begin{bmatrix}0&0&1\\1&0&0\\0&1&0\end{bmatrix},\qquad B\otimes C=\begin{bmatrix}0&C\\C&0\end{bmatrix}.$$

The first three columns place their ones in rows $5,6,4$ and the last three in rows $2,3,1$.

### 15. Vectorizing an outer product

*HW1 / P1.3.7*

Verify that if $x\in\mathbb{R}^m$ and $y\in\mathbb{R}^n$, then $y\otimes x=\operatorname{vec}(xy^T)$.

**PROOF**

**01–02 Read a column.** Entry $(i,j)$ is $x_i y_j$. Holding $j$ fixed and varying $i$ gives column $j$:

$$(xy^T)e_j=x(y^Te_j)=y_jx,\qquad xy^T=\begin{bmatrix}y_1x&y_2x&\cdots&y_nx\end{bmatrix}.$$

**03–04 Stack the columns.** Column stacking puts each column below the preceding one. In $y\otimes x$, each scalar $y_j$ is replaced by the entire block $y_jx$. The two constructions therefore give

$$\operatorname{vec}(xy^T)=\begin{bmatrix}y_1x\\ \vdots\\ y_nx\end{bmatrix}=y\otimes x\in\mathbb{R}^{mn}.$$

**05–06 Check the order.** Skipping $j-1$ blocks of length $m$ and moving to entry $i$ gives $k=(j-1)m+i$. Both vectors have value $x_i y_j$ there. Reversing the factors gives $x\otimes y=\operatorname{vec}(yx^T)$ instead. For $x=(2,3)^T$ and $y=(1,-2,4)^T$, we have

$$xy^T=\begin{bmatrix}2&-4&8\\3&-6&12\end{bmatrix},\qquad \operatorname{vec}(xy^T)=\begin{bmatrix}x\\-2x\\4x\end{bmatrix}.$$

The second entries already differ when the order is reversed:

$$y\otimes x=(2,3,-4,-6,8,12)^T,\qquad x\otimes y=(2,-4,8,3,-6,12)^T.$$

**Index order.** In Problem 14 the second index varies fastest in a block of length $n$. In Problem 15 the row index varies fastest in a column of length $m$.

Exercises: Golub & Van Loan, *Matrix Computations*, 4th ed. / HW1

## B1 Kronecker products and inverses: Problems 16–17

In Problem 17 the update may have rank less than two, even with $\widetilde{A}$ nonsingular.

### 16. Triangular orthogonal matrices

*HW2 / P2.1.5*

Show that a triangular orthogonal matrix is diagonal.

**PROOF**

**01–02 Solve for column $j$.** Suppose $Q$ is upper triangular. Since $Q^{-1}=Q^T$, we have $\prod_i q_{ii}=\det Q\ne0$. Thus every pivot is nonzero. Column $j$ of $Q^{-1}$ solves $Qz=e_j$.

**03–05 Propagate the zeros.** For $j<n$, the last row gives $q_{nn}z_n=0$, so $z_n=0$. If $i>j$ and every $z_k$ with $k>i$ has already vanished, row $i$ gives

$$q_{ii}z_i+\sum_{k=i+1}^{n}q_{ik}z_k=0\quad\Longrightarrow\quad q_{ii}z_i=0\quad\Longrightarrow\quad z_i=0.$$

For $n=4$, $j=1$, this forces $z_4,z_3,z_2$ to vanish in that order. For $j=n$ there is nothing below the diagonal to check. Hence $(Q^{-1})_{ij}=0$ whenever $i>j$.

**06–07 Compare the shapes.** The upper triangular $Q^{-1}$ equals the lower triangular $Q^T$. Thus $Q^T$, and hence $Q$, is diagonal. For lower triangular $Q$, apply this argument to $Q^T$. Now that $Q$ is diagonal, its unit column lengths give $q_{ii}^2=1$, so each $q_{ii}=\pm1$.

### 17. Inverting a symmetric update

*HW2 / P2.1.6*

Suppose $A\in\mathbb{R}^{n\times n}$ is symmetric and nonsingular and define

$$\widetilde{A}=A+\alpha(uu^T+vv^T)+\beta(uv^T+vu^T)$$

where $u,v\in\mathbb{R}^n$ and $\alpha,\beta\in\mathbb{R}$. Assuming that $\widetilde{A}$ is nonsingular, use the Sherman–Morrison–Woodbury formula to develop a formula for $\widetilde{A}^{-1}$.

**PROOF**

**01–02 Factor the update.** Set $U=\begin{bmatrix}u&v\end{bmatrix}$, $C=\begin{bmatrix}\alpha&\beta\\\beta&\alpha\end{bmatrix}$ and $V^T=CU^T$. Then

$$UV^T=UCU^T=(\alpha u+\beta v)u^T+(\beta u+\alpha v)v^T=\widetilde{A}-A.$$

**03–05 Justify the small inverse.** Solve $AW=U$, so $W=A^{-1}U$. Set $K=I_2+CU^TW$. Then

$$\widetilde{A}W=AW+UCU^TW=U(I_2+CU^TW)=UK.$$

Suppose $Kz=0$. Then $\widetilde{A}Wz=UKz=0$. Nonsingularity of $\widetilde{A}$ gives $Wz=0$, so $0=Kz=z+CU^T(Wz)=z$. Hence $K$ has trivial kernel and is invertible.

**06–07 Apply Woodbury.** Since $A$ is symmetric, $W^T=U^T(A^{-1})^T=U^TA^{-1}$. Substitution yields

$$\widetilde{A}^{-1}=A^{-1}-A^{-1}U(I_2+V^TA^{-1}U)^{-1}V^TA^{-1}=A^{-1}-WK^{-1}CW^T.$$

**08 Keep the order.** We never invert $C$, so $\alpha=\pm\beta$ is allowed. For $U=I_2$, $A^{-1}=\operatorname{diag}(1,2)$ and $\alpha=1$, $\beta=s\in\{-1,1\}$, we have $\det C=0$ but

$$K=\begin{bmatrix}2&2s\\s&3\end{bmatrix},\qquad \det K=6-2s^2=4,\qquad K^{-1}C=\frac{1}{4}C\ne CK^{-1}=\frac{1}{2}\begin{bmatrix}1&0\\s&0\end{bmatrix}.$$

**Compare with Problem 01.** There $K=I_2+C^2$ commutes with $C$. That example alone cannot reveal the effect of reversing the two factors in Problem 17.

Exercises: Golub & Van Loan, *Matrix Computations*, 4th ed. / HW2

## B2 Matrix norms and the SVD: Problems 18–19

Use the induced norm $\lVert A\rVert_p=\max_{\lVert x\rVert_p=1}\lVert Ax\rVert_p$ for $1\le p\le\infty$. The subscript $F$ denotes the Frobenius norm.

### 18. The norm of a submatrix

*HW3 / P2.3.2*

Let $B$ be any submatrix of $A$. Show that $\lVert B\rVert_p\le\lVert A\rVert_p$.

**PROOF**

**01–02 Pad the input.** Write $B=A(I,J)$, with distinct indices within each list $I=(i_1,\ldots,i_r)$ and $J=(j_1,\ldots,j_s)$. For any $x\in\mathbb{R}^s$, put $z_{j_\ell}=x_\ell$ and set every other entry of $z$ to zero. Adding zeros preserves $\lVert z\rVert_p=\lVert x\rVert_p$ for $1\le p\le\infty$.

**03–04 Keep only the selected rows.** For $w=Az$, only the columns in $J$ contribute:

$$w_{i_k}=\sum_{\ell=1}^{s}a_{i_k j_\ell}x_\ell=(Bx)_k,\qquad Bx=w_I.$$

For finite $p$, $\sum_{i\in I}|w_i|^p\le\sum_i|w_i|^p$ because the omitted terms are nonnegative. Taking $p$th roots gives $\lVert w_I\rVert_p\le\lVert w\rVert_p$. For $p=\infty$, use $\max_{i\in I}|w_i|\le\max_i|w_i|$.

**05–06 Maximize over unit inputs.** By the induced norm bound,

$$\lVert Bx\rVert_p\le\lVert Az\rVert_p\le\lVert A\rVert_p\lVert x\rVert_p\quad\Longrightarrow\quad\lVert B\rVert_p=\max_{\lVert x\rVert_p=1}\lVert Bx\rVert_p\le\lVert A\rVert_p.$$

For example, take $I=J=(1,3)$ and $x=(2,1)^T$. Then

$$Az=\begin{bmatrix}2&1&-1\\3&-2&2\\-1&2&1\end{bmatrix}\begin{bmatrix}2\\0\\1\end{bmatrix}=\begin{bmatrix}3\\8\\-1\end{bmatrix},\qquad Bx=\begin{bmatrix}3\\-1\end{bmatrix}.$$

The $1$-, $2$- and $\infty$-norms drop from $12,\sqrt{74},8$ to $4,\sqrt{10},3$, respectively.

### 19. Maximizing a bilinear quotient

*HW3 / P2.4.2*

Prove that if $A\in\mathbb{R}^{m\times n}$, then

$$\sigma_{\max}(A)=\max_{\substack{0\ne x\in\mathbb{R}^n\\0\ne y\in\mathbb{R}^m}}\frac{y^TAx}{\lVert x\rVert_2\lVert y\rVert_2}.$$

**PROOF**

**01–02 Bound the alignment.** Dividing $x$ and $y$ by their respective lengths leaves the quotient unchanged. Since the dot product can be negative, Cauchy–Schwarz gives

$$y^TAx\le|y^TAx|\le\lVert y\rVert_2\lVert Ax\rVert_2.$$

**03–05 Bound the stretch.** Take a full SVD $A=U\Sigma V^T$ with $\sigma_1$ largest. Set $z=V^Tx$ and $d=\min(m,n)$. Orthogonal factors preserve length, so

$$\lVert Ax\rVert_2^2=\lVert\Sigma z\rVert_2^2=\sum_{i=1}^{d}\sigma_i^2z_i^2\le\sigma_1^2\sum_{i=1}^{d}z_i^2\le\sigma_1^2\lVert z\rVert_2^2=\sigma_1^2\lVert x\rVert_2^2.$$

Taking square roots and dividing the first bound by $\lVert x\rVert_2\lVert y\rVert_2>0$ bounds the quotient by $\sigma_1$.

**06–07 Attain both bounds.** Choose the unit vectors $x=v_1$ and $y=u_1$. Then $Av_1=\sigma_1u_1$, so $u_1^TAv_1=\sigma_1$. This proves attainment. For $A=0$ every nonzero pair gives zero. For $A=\operatorname{diag}(3,1)$ and $x=(\cos\theta,\sin\theta)^T$, the stretch is $\sqrt{9\cos^2\theta+\sin^2\theta}$. It is exactly $3$ at $0^\circ$, but approximately $2.999594<3$ at $1^\circ$.

**Check Problem 19.** In Problem 05, $x=(1,1)^T/\sqrt{2}$ and $y=(1,1,0)^T/\sqrt{2}$ give $y^TAx=4$, the largest singular value.

Exercises: Golub & Van Loan, *Matrix Computations*, 4th ed. / HW3

## B2 Matrix norms and the SVD: Problems 20–21

Use the induced norm $\lVert A\rVert_p=\max_{\lVert x\rVert_p=1}\lVert Ax\rVert_p$ for $1\le p\le\infty$. The subscript $F$ denotes the Frobenius norm.

### 20. The norm of an orthogonal projector

*HW3 / P2.4.5*

Show that if $A\in\mathbb{R}^{m\times n}$ has rank $n$ with $1\le n\le m$, then
$$
\lVert A(A^TA)^{-1}A^T\rVert_2=1.
$$

**PROOF**

**01–03 Identify the projector.** Set $G=A^TA$. For $z\ne 0$, full column rank gives $z^TGz=\lVert Az\rVert_2^2>0$. Thus $G$ is invertible and $(G^{-1})^T=(G^T)^{-1}=G^{-1}$. For $P=AG^{-1}A^T$ we get
$$
P^T=P,\qquad P^2=AG^{-1}(A^TA)G^{-1}A^T=P,\qquad PA=AG^{-1}G=A.
$$

**04–06 Bound every length.** Write $x=Px+r$ with $r=(I-P)x$. The cross term vanishes:
$$
(Px)^Tr=x^TP^T(I-P)x=x^T(P-P^2)x=0.
$$
Hence $\lVert x\rVert_2^2=\lVert Px\rVert_2^2+\lVert r\rVert_2^2\ge\lVert Px\rVert_2^2$, so $\lVert P\rVert_2\le 1$. For example, project $x=(1+t,1-t)^T$ onto the line spanned by $(1,1)^T$. Problem 03 gives $Px=(1,1)^T$, so
$$
\frac{\lVert Px\rVert_2}{\lVert x\rVert_2}=\frac{\sqrt{2}}{\sqrt{(1+t)^2+(1-t)^2}}=\frac{1}{\sqrt{1+t^2}}.
$$
This ratio equals $1$ exactly at $t=0$, when $x$ is already on the line.

**07 Attain the bound.** Since $n\ge 1$, choose $z\ne 0$. Then $x=Az\ne 0$ and $Px=PAz=x$. Thus the maximum ratio is attained and $\lVert P\rVert_2=1$.

### 21. A rank bound for the Frobenius norm

*HW3 / P2.4.7*

Show that if $A\in\mathbb{R}^{m\times n}$, then
$$
\lVert A\rVert_F\le\sqrt{\operatorname{rank}(A)}\,\lVert A\rVert_2,
$$
thereby sharpening (2.3.7), which uses the factor $\sqrt{\min(m,n)}$.

**PROOF**

**01–03 Count positive singular values.** If $r=\operatorname{rank}(A)=0$, both sides vanish. Otherwise the SVD $A=U\Sigma V^T$ has $r$ positive singular values $\sigma_1\ge\cdots\ge\sigma_r>0$. Each diagonal entry of $A^TA$ is a squared column length. Using $U^TU=I$, cyclicity of trace and $V^TV=I$,
$$
\lVert A\rVert_F^2=\sum_j(A^TA)_{jj}=\operatorname{tr}(V\Sigma^T\Sigma V^T)=\operatorname{tr}(\Sigma^T\Sigma V^TV)=\sum_{i=1}^r\sigma_i^2.
$$

**04–06 Bound each square.** Each term is at most $\sigma_1^2=\lVert A\rVert_2^2$. Taking square roots gives
$$
\lVert A\rVert_F^2\le r\sigma_1^2\quad\Longrightarrow\quad\lVert A\rVert_F\le\sqrt{r}\,\lVert A\rVert_2\le\sqrt{\min(m,n)}\,\lVert A\rVert_2.
$$
The second inequality is strict if $0<r<\min(m,n)$.

**07 Test equality.** The gap $r\sigma_1^2-\lVert A\rVert_F^2=\sum_{i=1}^r(\sigma_1^2-\sigma_i^2)$ vanishes exactly when all positive singular values coincide, since each term is nonnegative. For example, the singular values $(3,2,0)$ give
$$
\lVert A\rVert_F^2=9+4=13,\qquad r\lVert A\rVert_2^2=2\cdot 9=18,\qquad \operatorname{gap}=18-13=5.
$$

**Try the earlier matrices.** In Problem 03, $Py=y$ for $y=(1,1)^T$. For Problem 05, the bound in Problem 21 reads $2\sqrt{5}<4\sqrt{2}$.

Exercises: Golub & Van Loan, *Matrix Computations*, 4th ed. / HW3

## B3 Elimination and quadratic forms: Problems 22–23

Use exact arithmetic. In Problem 23, $A(1:k,1:k)$ is the leading $k\times k$ submatrix and $A^{(0)}=A$.

### 22. A finite inverse series and its norm

*HW4 / P3.1.2*

Suppose $L=I_n-N$ is unit lower triangular where $N\in\mathbb{R}^{n\times n}$. Show that
$$
L^{-1}=I_n+N+N^2+\cdots+N^{n-1}.
$$
What is the value of $\lVert L^{-1}\rVert_F$ if $N_{ij}=1$ for all $i>j$?

**PROOF**

**01–03 Why the series stops.** A nonzero term in $(N^r)_{ij}$ needs $r$ strict decreases $i=i_0>i_1>\cdots>i_r=j$ since $N$ is strictly lower triangular. There are only $n$ indices, so $N^n=0$. The intermediate powers cancel, giving
$$
(I-N)(I+N+\cdots+N^{n-1})=(I+N+\cdots+N^{n-1})-(N+\cdots+N^n)=I-N^n=I.
$$

**04–06 Count paths for $n=5$.** Set $X=L^{-1}$ and $N_{ij}=1$ for $i>j$. At $n=5$, $(N^2)_{51}=3$ because the intermediate index can be $2,3$ or $4$. Adding the four powers to $I_5$ gives $X$.
$$
N=\begin{bmatrix}
0&0&0&0&0\\
1&0&0&0&0\\
1&1&0&0&0\\
1&1&1&0&0\\
1&1&1&1&0
\end{bmatrix},\quad
N^2=\begin{bmatrix}
0&0&0&0&0\\
0&0&0&0&0\\
1&0&0&0&0\\
2&1&0&0&0\\
3&2&1&0&0
\end{bmatrix},\quad
N^3=\begin{bmatrix}
0&0&0&0&0\\
0&0&0&0&0\\
0&0&0&0&0\\
1&0&0&0&0\\
3&1&0&0&0
\end{bmatrix},\quad
N^4=\begin{bmatrix}
0&0&0&0&0\\
0&0&0&0&0\\
0&0&0&0&0\\
0&0&0&0&0\\
1&0&0&0&0
\end{bmatrix},\quad
X=\begin{bmatrix}
1&0&0&0&0\\
1&1&0&0&0\\
2&1&1&0&0\\
4&2&1&1&0\\
8&4&2&1&1
\end{bmatrix}.
$$
At $(5,1)$ we get $1+3+3+1=8$. For any $n$ and $i>j$, include or skip each of the $i-j-1$ indices between $j$ and $i$. Each subset gives one decreasing path of weight $1$, so $X_{ij}=2^{i-j-1}$. Also $X_{ii}=1$ and $X_{ij}=0$ for $i<j$.

**07–08 Why the entries double.** Solve $Lx=e_j$ for column $j$. Then $x_i=0$ above row $j$, $x_j=1$, and $x_i=\sum_{k=j}^{i-1}x_k$ for $i>j$. If $j<n$, then $x_{j+1}=1$. For $j<i<n$, $x_{i+1}=\sum_{k=j}^{i-1}x_k+x_i=x_i+x_i=2x_i$.

**09–10 Square each row.** For $n=5$ the fifth row contributes $8^2+4^2+2^2+1^2+1^2=86$. All five rows give
$$
\lVert X\rVert_F^2=1+2+6+22+86=117,\qquad \boxed{\lVert X\rVert_F=\sqrt{117}=3\sqrt{13}}.
$$

**11–13 Sum two geometric series.** Let $S_i=\sum_j X_{ij}^2$. The diagonal contributes $1$. Below it, squaring $2^{i-j-1}$ gives $4^{i-j-1}$. The first row has an empty sum below the diagonal. Hence
$$
S_i=1+\sum_{s=0}^{i-2}4^s=1+\frac{4^{i-1}-1}{3}=\frac{4^{i-1}+2}{3},\qquad
\lVert X\rVert_F^2=\sum_{i=1}^n S_i=\frac{1}{3}\left(\sum_{i=1}^n 4^{i-1}+2n\right)=\frac{1}{3}\left(\frac{4^n-1}{3}+2n\right).
$$
Thus $\lVert X\rVert_F^2=(4^n+6n-1)/9$ and $\boxed{\lVert L^{-1}\rVert_F=\sqrt{4^n+6n-1}/3}$. **14 Check.** At $n=5$, $(4^5+30-1)/9=117$.

### 23. Leading determinants and pivots

*HW4 / P3.2.1*

Verify Equation (3.2.6). Let $A^{(k-1)}$ denote the result of $k-1$ steps of Gaussian elimination without row exchanges on $A\in\mathbb{R}^{n\times n}$, assuming these steps are possible. The identity is
$$
\det A(1:k,1:k)=\prod_{i=1}^k a_{ii}^{(k-1)}.
$$

**PROOF**

**01–03 Track the block.** Put $B_j=A^{(j)}(1:k,1:k)$. At step $j<k$, each update $R_i\leftarrow R_i-m_{ij}R_j$ with $j<i\le k$ uses two rows of the block. By linearity in row $i$, the extra determinant has two identical rows and vanishes. Updates to rows $i>k$ leave the block untouched. Hence $\det B_j=\det B_{j-1}$.

**04–05 Read the diagonal.** The pivot row has zeros before column $j$, so clearing column $j$ preserves earlier zeros. Thus $B_{k-1}$ is upper triangular. Successive first-column expansions give
$$
\det A(1:k,1:k)=\det B_0=\det B_{k-1}=\prod_{i=1}^k a_{ii}^{(k-1)}.
$$

**06–07 Identify the pivots.** For $i<k$, step $i$ and later steps change only rows below $i$. Thus $a_{ii}^{(k-1)}=a_{ii}^{(i-1)}$; for $i=k$ the superscripts already agree. Only the first $k-1$ pivots serve as divisors. For example, a final diagonal $(2,3,8)$ gives $48$, while $(2,3,0)$ gives $0$ with both steps still valid. For $k=1$ no elimination is needed.

**Numerical checks.** For $n=1,\ldots,5$, $\lVert L^{-1}\rVert_F^2=1,3,9,31,117$. Problem 07 gives leading determinants $2,6,24$.

Exercises: Golub & Van Loan, *Matrix Computations*, 4th ed. / HW4

## B3 Elimination and quadratic forms: Problems 24–25

Use strict dominance by rows in Problem 24 and the real quadratic-form convention in Problem 25.

### 24. Strict row diagonal dominance

*HW4 / P4.1.1*

Show that if all the inequalities in (4.1.1) are strict inequalities, then $A$ is nonsingular. Explicitly, for $A\in\mathbb{R}^{n\times n}$ assume
$$
|a_{ii}|>\sum_{j\ne i}|a_{ij}|\qquad(i=1,\ldots,n).
$$

**PROOF**

**01–03 Choose the critical row.** Strict dominance holds in every row. If $Ax=0$ for $x\ne 0$, choose any $k$ with $|x_k|=\lVert x\rVert_\infty>0$. Then $|x_j|\le |x_k|$ for all $j$. Row $k$ requires $a_{kk}x_k=-\sum_{j\ne k}a_{kj}x_j$.

**04–07 Rule out cancellation.** First use the triangle inequality, then the largest coordinate, and finally strict dominance multiplied by the positive number $|x_k|$:
$$
|a_{kk}|\,|x_k|=\left|\sum_{j\ne k}a_{kj}x_j\right|\le\sum_{j\ne k}|a_{kj}|\,|x_j|\le|x_k|\sum_{j\ne k}|a_{kj}|<|a_{kk}|\,|x_k|.
$$
This contradiction gives $\ker A=\{0\}$, so the square matrix $A$ is nonsingular. For example, in row $(2,5,1)$ with $|x_2|=\lVert x\rVert_\infty=3$, the off-diagonal terms have combined magnitude at most $(2+1)3=9$, too small to cancel a term of magnitude $15$.

**08 Test weak dominance.** The matrix $\begin{bmatrix}1&1\\1&1\end{bmatrix}$ satisfies equality in both rows but sends $(1,-1)^T$ to zero. Without the strict inequality, cancellation is possible.

### 25. A norm from a quadratic form

*HW4 / P4.2.6*

Show that the function $f(x)=\frac{\sqrt{x^TAx}}{2}$ is a vector norm on $\mathbb{R}^n$ if and only if $A$ is positive definite. Here positive definiteness means $x^TAx>0$ for every nonzero real $x$.

**PROOF**

**01–03 Reduce to Euclidean length.** Suppose $x^TAx>0$ for $x\ne 0$. The scalar $x^TAx$ equals its transpose $x^TA^Tx$. Thus $S=(A+A^T)/2$ satisfies $x^TSx=x^TAx$ and is symmetric positive definite, even if $A$ is nonsymmetric. Cholesky gives $S=GG^T$ with invertible $G$. Set $T=G^T/2$. Then
$$
f(x)=\frac{1}{2}\sqrt{x^TGG^Tx}=\frac{1}{2}\lVert G^Tx\rVert_2=\lVert Tx\rVert_2.
$$

**04–06 Verify the norm axioms.** This length is nonnegative and vanishes exactly when $Tx=0$, equivalently $x=0$ since $T$ is invertible. Linearity gives $f(cx)=\lVert cTx\rVert_2=|c|f(x)$ for $c\in\mathbb{R}$, and
$$
f(x+y)=\lVert Tx+Ty\rVert_2\le\lVert Tx\rVert_2+\lVert Ty\rVert_2=f(x)+f(y).
$$
For example, if $Tx$ and $Ty$ have lengths $2$ and $3/2$ and angle $\theta$, then
$$
\lVert Tx+Ty\rVert_2^2=2^2+(3/2)^2+2\cdot 2\cdot(3/2)\cos\theta=\frac{25}{4}+6\cos\theta.
$$
The gap $f(x)+f(y)-f(x+y)=7/2-\sqrt{25/4+6\cos\theta}$ is exactly $0$ at $0^\circ$ and approximately $0.000131$ at $1^\circ$.

**07 Prove the converse.** If $f$ is a norm, then $x\ne 0$ implies $f(x)>0$, hence $x^TAx=4f(x)^2>0$. This is precisely the stated positive definiteness.

**Compare with Problem 12.** That matrix is nonsymmetric, yet its symmetric part has an invertible Cholesky factor. It satisfies the quadratic-form definition in Problem 25.

Exercises: Golub & Van Loan, *Matrix Computations*, 4th ed. / HW4
