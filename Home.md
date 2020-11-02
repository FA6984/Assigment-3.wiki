Welcome to the Assigment-3 wiki!

This is my query code 
SELECT C.Country, H.Height, C.Name, C.Position, CO.Continent
FROM Country AS C, Height AS H, Continent AS CO
WHERE (((C.Country)=[CO].[Country]) 
AND 
((C.Name)=[H].[Name]) 
AND 
((CO.Continent)='Europe'));


