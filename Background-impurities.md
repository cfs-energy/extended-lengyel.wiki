## Accounting for multiple impurity species

We can extend the model to handle multiple impurity species. We'll consider two types of impurities: "seed" impurities which we control the density of, and "fixed" impurities which have a fixed concentration.

We can straightforwardly replace

$$
c_z L_{INT}^{a \to b} \to \sum_z c_z L_{INT,z}^{a \to b} \to \sum_{z=seed} c_z L_{INT,z}^{a \to b} + \sum_{z=fixed} c_z L_{INT,z}^{a \to b}
$$

Next, let's define some shorthand where

$$
cL_s^{a \to b} = \sum_{z=seed} c_z L_{INT,z}^{a \to b}
$$

and

$$
L_f^{a \to b} = \sum_{z=fixed} c_z L_{INT,z}^{a \to b}
$$

We'll also write $k=2\kappa_{e}n_{e,u}^2 T_{e,u}^2$ as a shorthand for the next bit of the derivation (but don't consider this a definition — we won't use it again). Then

$$
q_b^2 - q_a^2 =k (c L_s^{a \to b} + L_f^{a \to b})
$$

We can then write

$$
\left(q_{div}/b\right)^2 - q_{cc}^2 - k L_f^{cc \to div}= k c L_s^{cc \to div}
$$
$$
q_u^2 - q_{div}^2 -k L_f^{div \to u}= k c L_s^{div \to u}
$$

Dividing one by the other, we get

$$
\frac{q_{div}^2/b^2 - q_{cc}^2 -k L_f^{cc\to div}}{q_u^2 - q_{div}^2 - k L_f^{div\to u}} = \frac{L_s^{cc \to div}}{L_s^{div \to u}}
$$

which we then solve for $q_{div}$

$$
L_s^{div \to u} (q_{div}^2/b^2 - q_{cc}^2 -k L_f^{cc\to div}) = L_s^{cc \to div} (q_u^2 - q_{div}^2 - k L_f^{div\to u})
$$

$$
(L_s^{div \to u}/b^2 + L_s^{cc \to div})q_{div}^2 = L_s^{div \to u}(q_{cc}^2 + k L_f^{cc\to div}) + L_s^{cc \to div}(q_u^2 - k L_f^{div\to u})
$$
$$
q_{div}^2 = \frac{L_s^{div \to u}(q_{cc}^2 + k L_f^{cc\to div}) + L_s^{cc \to div}(q_u^2 - k L_f^{div\to u})}{L_s^{div \to u}/b^2 + L_s^{cc \to div}}
$$

Putting back in the full expression for $k$, 

$$
q_{div}^2 = \frac{L_s^{div \to u}(q_{cc}^2 + 2\kappa_{e}n_{e,u}^2 T_{e,u}^2 L_f^{cc\to div}) + L_s^{cc \to div}(q_u^2 - 2\kappa_{e}n_{e,u}^2 T_{e,u}^2 L_f^{div\to u})}{L_s^{div \to u}/b^2 + L_s^{cc \to div}}
$$

This is a bit of a mess, but it does simplify to the 'original' extended Lengyel $q_{div}$ if there are no background impurities.

Then, using this expression for $q_{div}$, we can add the two Lengyel equations together to get

$$
q_u^2 + \left(1/b^2 -1\right)q_{div}^2 - q_{cc}^2 -k L_f^{cc \to u}= k c L_s^{cc \to u}
$$
$$
c = \frac{q_u^2 + \left(1/b^2 -1\right)q_{div}^2 - q_{cc}^2 -k L_f^{cc \to u}}{k L_s^{cc \to u}}
$$
$$
c = \frac{q_u^2 + \left(1/b^2 -1\right)q_{div}^2 - q_{cc}^2}{2\kappa_{e}n_{e,u}^2 T_{e,u}^2 L_s^{cc \to u}}-\frac{L_f^{cc \to u}}{L_s^{cc \to u}}
$$

Again, this reduces to the 'original' extended Lengyel model if there are no background impurities.