# Simulations to investigate the annual temperature profile.

A correct evolution of the temperature field is essential as a proper basis for bio-geochemical simulations.

pyGETM contains some configuration settings that influences the structure of the temperature field. In the following simulations are carried out where these settings are changed. As a measure of the impact a Hovmöller diagram is produced at the deepest point of the lake - i.e. around 43 m.
A very important process for the development of the temperature distribution is the distribution of the short wave radiation through the water column. As an illustration is below given the results of a 4 year GOTM simulation for the deepest point of Lake Kinneret where two different Jerlov water types are used. The meteo-forcing is ERA5.

![jerlov_i](https://github.com/user-attachments/assets/fd961c2a-34a2-4e90-88ad-09f656a5b17e)

![jerlov_iii](https://github.com/user-attachments/assets/f09cbf06-1736-47e8-9d8f-0f0b4c60fdcb)

It is clear that the penetration depth os the short wave radiation has a strong impact on the temperature field.

An inherent issue with the sigma-coordinate models are the pressure-gradient

## Run 1 - reference run

![run1_temp](https://github.com/user-attachments/assets/33104b0d-c71e-4c60-a9a3-66e22d2698cc)

## Run 2

* Scale factor on wind is 0.75

![run2_temp](https://github.com/user-attachments/assets/7e1e1add-82f6-4fd9-a23b-d20ed056ff85)

## Run 3

* Jerlov type III - (A=0.78, g1=1.4, g2=7.9)

![run3_temp](https://github.com/user-attachments/assets/7f444378-b427-42bc-a775-ad2ea273ef4b)

## Run 4

* Salt: 0.4 -> 0.1
* Jerlov: II -> III
* Read from gotm.yaml- instead of using GOTM defaults

![run4_tmp](https://github.com/user-attachments/assets/d043d05b-4c9a-4356-9c3f-5dff9a671eab)

## Run 5

* As 4 - but with wind scaling of 0.75

![run5_temp](https://github.com/user-attachments/assets/35734259-3dc9-4e18-8bea-312c02f5f955)

## Run 6

* As 5 but with Dgamma=20

![run6_temp](https://github.com/user-attachments/assets/822105f5-1ce9-49f7-9788-8697a2996262)

## Run 7

* As 6 but with Albedo according to Cogley (default is Payne)

![run7_temp](https://github.com/user-attachments/assets/ac60ea4f-bc8c-425f-8153-3ea89ca8e9e3)

## Run 8

* As 1 - but with 15 vertical layers

![run8_temp](https://github.com/user-attachments/assets/b067bb7a-be53-4c26-989e-10fa9194daa2)

## Run 9

* As 1 - but with a minimum depth of 5 m

![run9_temp](https://github.com/user-attachments/assets/35f69035-ad5b-47e8-9b82-699c366828f6)

## Run 10

* As 1 - but with
* Pure sigma coordinates
* Minimum depth is set to 5 meter

![run10_temp](https://github.com/user-attachments/assets/14372d9c-a43c-4d28-afee-271f49449eb5)



