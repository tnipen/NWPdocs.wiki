This is the "main" weather forecasting product. The current domain covers Norway, Sweden, Finland, and Estonia. The model is run with 75 seconds timesteps for a total of 66 hours, with output saved for each hour. It has a horizontal grid of 2.5km. The current version is run with 5 new ensemble members each hour, but we aggregate these into one 30-member (so-called lagged) ensemble  each 6 hour.

See [MEPS description](https://github.com/metno/NWPdocs/wiki/MEPS-AROME-Arctic) for more details and a domain map (TODO).

[About MEPS](https://drive.google.com/file/d/0B-SaEtrDE91WWEJoNkJiUm5TNzg/view)(to be updated)

|Product                       | Contents
|--------------------------------- | ------------------------------------------------------------------------ |
| meps_lagged_latest               | 30 ensemble members, basic surface variables |
| meps_lagged_subset               | 30 ensemble members, many variables |
| meps_det_subset               | Control member, many variables |