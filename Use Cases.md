### Aquiring all basic data

A user can initially obtain only the basic data in order to use the database entries to get specific stations within various contexts. See an example of initial execution:

```bash
$ hidrocli --skip
Enter API username: *******
Enter API password: *******
Bacia:
Request: 100%|██████████████████████████████████| Jobs 1/1 [00:00/00:00, 1.39 job/s, Workers: 1/1, errors 0]
Request status: [Pending: 0, Failed: 0, Invalid: 0, Completed: 1, Empty: 0]
No pending jobs for Bacia.

SubBacia:
Request: 100%|██████████████████████████████████| Jobs 1/1 [00:00/00:00, 2.37 job/s, Workers: 1/1, errors 0]
Request status: [Pending: 0, Failed: 0, Invalid: 0, Completed: 1, Empty: 0]
No pending jobs for SubBacia.

Entidade:
Request: 100%|██████████████████████████████████| Jobs 1/1 [00:01/00:01, 0.61 job/s, Workers: 1/1, errors 0]
Request status: [Pending: 0, Failed: 0, Invalid: 0, Completed: 1, Empty: 0]
No pending jobs for Entidade.

Municipio:
Request: 100%|██████████████████████████████████| Jobs 1/1 [00:01/00:01, 1.05 job/s, Workers: 1/1, errors 0]
Request status: [Pending: 0, Failed: 0, Invalid: 0, Completed: 1, Empty: 0]
No pending jobs for Municipio.

Rio:
Request: 100%|██████████████████████████████████| Jobs 1/1 [00:02/00:02, 0.53 job/s, Workers: 1/1, errors 0]
Request status: [Pending: 0, Failed: 0, Invalid: 0, Completed: 1, Empty: 0]
No pending jobs for Rio.

Estado:
Request: 100%|██████████████████████████████████| Jobs 1/1 [00:00/00:00, 1.99 job/s, Workers: 1/1, errors 0]
Request status: [Pending: 0, Failed: 0, Invalid: 0, Completed: 1, Empty: 0]
No pending jobs for Estado.

Estacao:
Request: 100%|██████████████████████████████| Jobs 27/27 [00:42/00:42, 0.45 job/s, Workers: 27/27, errors 0]
Request status: [Pending: 0, Failed: 0, Invalid: 0, Completed: 27, Empty: 0]
No pending jobs for Estacao.
```

In a few minutes, it was possible to obtain all basic data, as well as all stations in the national territory. If the *--skip* option were not present, the application would continue execution by acquiring time series data for all acquired stations. Since most studies focus on specific regions, it is possible to obtain granularity using the basic data.

### Aquiring specific data from a region

Take this use case as example:

"A researcher wants to study flood risk in the Paraopeba River basin, a region with a recent history of critical hydrological events. To do this, the researcher needs time-series data on river levels (stage) from monitoring stations within the basin, as well as the spatial locations of these stations."

Since this hypotetic user knows the name of the river, the following query can be executed:

```bash
$ sqlite3 db/hidro.db -header "SELECT * FROM Rio WHERE LOWER(Nome) LIKE '%paraopeba%';"
╭───────────────┬──────────┬────────────┬─────────────┬────────────────┬────────────┬────────────────────────────┬─────────╮
│     Nome      │  Codigo  │ Jurisdicao │ BaciaCodigo │ SubBaciaCodigo │ RegistroID │          DataIns           │ DataAlt │
╞═══════════════╪══════════╪════════════╪═════════════╪════════════════╪════════════╪════════════════════════════╪═════════╡
│ RIO PARAOPEBA │ 40300000 │          2 │           4 │             40 │       6086 │ 2026-08-13 10:39:01.699526 │ NULL    │
│ RIO PARAOPEBA │ 58642000 │          2 │           5 │             58 │       8911 │ 2026-08-13 10:39:01.700797 │ NULL    │
╰───────────────┴──────────┴────────────┴─────────────┴────────────────┴────────────┴────────────────────────────┴─────────╯
```

Since stations holds the codes from river, sub-basins and basins, it is possible to aquire the specific stations within those data:

```bash
$ sqlite3 db/hidro.db "SELECT COUNT(*) FROM Estacao WHERE RioCodigo IN (40300000, 58642000);"
╭──────────╮
│ COUNT(*) │
╞══════════╡
│       92 │
╰──────────╯
```

Now the user knows that the region of interest holds 92 stations, and now it is possible to aquire the specific data from this region:

```bash
$ STATIONS=$(sqlite3 db/hidro.db "SELECT Codigo FROM Estacao WHERE RioCodigo IN (40300000, 5m8642000);" | tr '\n' ' ')
$ hidrocli --run Cotas --stations $STATIONS

Bacia:
No pending jobs for Bacia.

SubBacia:
No pending jobs for SubBacia.

Entidade:
No pending jobs for Entidade.

Municipio:
No pending jobs for Municipio.

Rio:
No pending jobs for Rio.

Estado:
No pending jobs for Estado.

Estacao:
No pending jobs for Estacao.

Cotas:
[WARNING 2026-11-30 12:12:20]: No period data for stations [40537000, 40701000, 40701500, 40710001, 40720001, 40720003, 40740050, 40740070, 40740400, 40740420, 40740500, 40740550, 40740600, 40740610, 40740650, 40740700, 40740750, 40740760, 40740770, 40740780, 40740800, 40740900, 40741000, 40750000, 40750050, 40787000, 40791000, 40797000, 40797500, 40800006, 40800007, 40800010, 40800020, 40800030, 40800040, 40800050, 40800100, 40800150, 40800300, 40800305, 40800310, 40800315, 40800320, 40800400, 40850010, 40850090, 40850100, 40865410, 40865420, 40865430, 40865440, 40865460, 40865470, 40866100, 40866120, 40867000] in Cotas.
Check: 100%|██████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| Windows 36/36 [00:00/00:00, 0.00 window/s, jobs created: 891, jobs updated: 0]
Request: 100%|██████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| Jobs 891/891 [01:43/01:43, 4.23 job/s, Workers: 10/10, errors 0]
Request status: [Pending: 0, Failed: 0, Invalid: 0, Completed: 503, Empty: 388]
```

After some minutes, the user aquired all stage data of the stations within the area of interest, and now he can analyse and work it in whatever way is necessarie for the research. There is an [example](https://github.com/ctxmc/hidrodb/blob/main/examples/paraopeba.py) using plotfy as well:

![Paraopepa Example](https://github.com/ctxmc/hidrodb/blob/main/examples/paraopeba.png?raw=true)

