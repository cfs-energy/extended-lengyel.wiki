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

Then

$$
q_b^2 - q_a^2 =2\kappa_{e}n_{e,u}^2 T_{e,u}^2 (c L_s^{a \to b} + L_f^{a \to b})
$$

We can then write

$$
\left(q_{div}/b\right)^2 - q_{cc}^2 = 2\kappa_{e}n_{e,u}^2 T_{e,u}^2 (c L_s^{cc \to div} + L_f^{cc \to div})
$$
$$
q_u^2 - q_{div}^2 = 2\kappa_{e}n_{e,u}^2 T_{e,u}^2 (c L_s^{div \to u} + L_f^{div \to u})
$$

Dividing one by the other, we get

$$
\frac{\left(q_{div}/b\right)^2 - q_{cc}^2}{q_u^2 - q_{div}^2} = \frac{c L_s^{cc \to div} + L_f^{cc \to div}}{c L_s^{div \to u} + L_f^{div \to u}}
$$

which we can then solve for $q_{div}$

$$
(q_{div}^2/b^2 - q_{cc}^2)(c L_s^{div \to u} + L_f^{div \to u}) = (q_u^2 - q_{div}^2)(c L_s^{cc \to div} + L_f^{cc \to div})
$$
