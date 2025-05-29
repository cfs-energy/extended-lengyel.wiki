# Accounting for background impurities

## The basic Lengyel equations

The Lengyel model is derived by assuming that all heat is carried by electron heat conduction, and that static pressure is conserved. This lets us write

$$
\frac{dq_{cond}}{dx} = n_e^2 c_z L_z(T_e)
$$
$$
\frac{dT_e}{dx} = \frac{q_{cond}}{\kappa_{e} T_e^{5/2}}
$$
$$
\frac{dn_e}{dx} = -\frac{n_e}{T_e} \frac{dT_e}{dx}
$$

We can combine the first two equations to write

$$
q\frac{dq}{dx} = \kappa_{e}T_e^{5/2} \frac{dT_e}{dx}n_e^2 c_z L_z(T_e)
$$

which we can then integrate (using $n_e T_e = const$) to find

$$
\int_a^b q\frac{dq}{dx}dx = \int_a^b \kappa_{e}T_e^{5/2} \frac{dT_e}{dx}n_e^2 c_z L_z(T_e)dx
$$
$$
\implies q_b^2 - q_a^2 =2\kappa_{e}n_{e,u}^2 T_{e,u}^2c_z L_{INT}^{a \to b}
$$
where
$$
L_{INT}^{a \to b}=\int_{T_a}^{T_b} L_z(T_e) \sqrt{T_e} dT_e
$$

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

## Deriving a Lengyel model with fixed and seed impurities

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

## Conclusion

If using seed impurities in some fixed ratio, such that 

$$
cL_s^{a \to b} = \sum_{z=seed} c_z L_{INT,z}^{a \to b} \implies L_s^{a \to b} = \sum_{z=seed} c_z/c L_{INT,z}^{a \to b}
$$

and with fixed impurities

$$
L_f^{a \to b} = \sum_{z=fixed} c_z L_{INT,z}^{a \to b}
$$

The heat flux at the divertor entrance will be

$$
q_{div}^2 = \frac{L_s^{div \to u}(q_{cc}^2 + 2\kappa_{e}n_{e,u}^2 T_{e,u}^2 L_f^{cc\to div}) + L_s^{cc \to div}(q_u^2 - 2\kappa_{e}n_{e,u}^2 T_{e,u}^2 L_f^{div\to u})}{L_s^{div \to u}/b^2 + L_s^{cc \to div}}
$$

and the seed impurity concentration will be

$$
c = \frac{q_u^2 + \left(1/b^2 -1\right)q_{div}^2 - q_{cc}^2}{2\kappa_{e}n_{e,u}^2 T_{e,u}^2 L_s^{cc \to u}}-\frac{L_f^{cc \to u}}{L_s^{cc \to u}}
$$
