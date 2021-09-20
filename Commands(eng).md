## Dependencies
- All commands are based on `npm` or `yarn`, the package manager of `node.js`. Therefore, to use the command, `node.js` must be installed.
- Also, among these commands, commands with keywords `update`, `setup`, and `import` have database dependencies. The database must be running for this to work.

## command

### `download:address:daily`

- Download [Korean street name address daily change](https://www.juso.go.kr/addrlink/addressBuildDevNew.do?menu=match) and record it in `PROJECT_ROOT/resources/daily/`.
  - Download the file corresponding to the execution date.
- It's best to do a `crontab' between 08:00 and 09:00.
- The file name has the format `AlterD.JUSUMT.20210902.MATCHING_[ROAD|JUSO|JIBUN|ADDINFO].txt`.

### `download:address:total`

- Download [All Korean street name addresses](https://www.juso.go.kr/addrlink/addressBuildDevNew.do?menu=match) and record it in `PROJECT_ROOT/resources/total/`.
  - Download the file corresponding to the execution month. If it is September 14, 2021, download the full data for September 2021.
- The file name takes the form below.
  - Additional information: `additional_info_region name.txt`
  - Road name address: `roadname_address_region name.txt`
  - Jibun address: `jibun_address_region name.txt`
  - Road name code: `roadname_code.txt`

### `download:summary:total`

- Download [Korea Location Information Summary](https://www.juso.go.kr/addrlink/addressBuildDevNew.do?menu=geodata) and record it in `PROJECT_ROOT/resources/total/`.
  - Download the file corresponding to the execution month. If it is September 14, 2021, download the full data for September 2021.
- The file name has the format `entrc_region name.txt`.

### `download:summary:monthly`

- Download [Korea Location Information Summary Monthly Changes](https://www.juso.go.kr/addrlink/addressBuildDevNew.do?menu=geodata) and record it in `PROJECT_ROOT/resources/month/`.
  - Download the file corresponding to the execution month. If it is September 14, 2021, download the change data for September 2021.
- The file name has the format `entrc_mod.txt`.

### `download:zipcode:total`

- Download [All Korean Postal Codes](https://www.epost.go.kr/search/zipcode/areacdAddressDown.jsp) and record it in `PROJECT_ROOT/resources/total/`.
  - Download the file corresponding to the execution month. If it is September 14, 2021, download the full data for September 2021.
- The file name has the format `zipcode_region name.txt`.

### `setup:import:address`

- First create the schema of the database using [Prisma ORM](https://www.prisma.io/).
- After [`download:address:total`](https://github.com/SWM-SparkPlus/db-updater/wiki/Commands#downloadaddresstotal), the data written to the file system is imported into the database.
  - Use the [`MYSQL LOAD DATA`](https://dev.mysql.com/doc/refman/8.0/en/load-data.html) command.
  - Target MySQL container applications. Therefore, after data download, a container using the `volume` option must be created for the command to work properly.
- It takes about 5 minutes based on x86_64 4 Core CPU.

### `setup:integrated:address`

- This command should be used after executing [`setup:import:address`](https://github.com/SWM-SparkPlus/db-updater/wiki/Commands#setupimportaddress).
  - Execute the command for the entire table through the above command.
- This is a command to create an integrated address database to be used in [Spark+ Plugin] (https://github.com/SWM-SparkPlus/spark-plugin) from the street name code, street name address, and lot number address table.

### `update:address:daily`

- This command executes daily database update.
- This is a command to download the daily change of the street name address developer center and update the downloaded data to the database.
- Execute the [`download:address:daily`](https://github.com/SWM-SparkPlus/db-updater/wiki/Commands#downloadaddressdaily) command first.

### `update:address:acc`

- This command executes the database cumulative update.
  - Cumulative update refers to updating the database by applying changed data from September 1 to the execution date, since all data is distributed on the 1st of every month.
- Download data for the cumulative number of days and perform database update operations.

### `prisma:init`

- It plays the role of synchronizing the schema of the database with the [`PROJECT_ROOT/prisma/prisma.schema`](https://github.com/SWM-SparkPlus/db-updater/blob/master/prisma/schema.prisma) file. do.
- Synchronization is possible in less than 5 seconds.

### `setup:all`

- Run database file download - create - import - update script