# Train API

This repository contains code for checking some travel information from NS trains using their API.
Specifically, for the "Leiden Centraal" station it checks which trains are leaving within the next half hour, 
which trains will stop at a given station, 
and which trains have a change in departure time or track, or are cancelled altogether.

You can change which station to look up the information for, but will need to get your own key to interact with the API.
To do this you need to create an account on https://apiportal.ns.nl/.

Applied methods in this script are: interacting with an API, using datetime objects.
