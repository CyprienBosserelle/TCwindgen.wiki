# Concept
TCgenwind uses synthetic wind models to generate a wind field for input in a wave/storm surge model.
The code is meant to quickly generate boundary condition to be able to use it operationally. 

The code first creates a regular geographic grid in a selected domain and then create a wind profile following a type of wind profile (e.g. Holland) then calculate the wind field using a selected method (e.g. McConochie).
The ind a pressure profile is then saved in the desired file format.

# inputs

# outputs