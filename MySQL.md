# Creating Smart MySQL PDO

For further detailed info see the online Phpdocs ( coming soon! )

In order to create a SmartPDO of Mysql use the following code:

	<?php

	require_once __DIR__ . '/../vendor/autoload.php'; 

	/**
	 * SmartPDO MySQL handler 
	 * 
	 * @var \SmartPDO\MySQL $MySQL
	 */
	$MySQL = new \SmartPDO\MySQL("smartpdo", "PvZZMGeeAp0UPtC4", "smartpdo", "spdo");
	
	print_r($MySQL);

When running the script the output will be:

	SmartPDO\MySQL Object
	(
		[pdo] => PDO Object
			(
			)

		[prefix:SmartPDO\MySQL:private] => spdo_
		[tables:SmartPDO\MySQL:private] => Array
			(
				[spdo_customer] => ID,name
				[spdo_licences] => ID,customerId,licenseId,expires
			)

	)

* pdo: the MySQL PDO is public and can be used
* prefix: all tables starting with "spdo_" will be loaded, and is limited to these tables
* tables: all available tables will be listed here with all the Columns in CSV format

# Select a Table

With the `$MySQL` we can select a table. You can provide the full table name, but the prefix will be added if the table isn't found.

	/**
	 * Get a table from the database
	 *
	 * @var \SmartPDO\MySQL\Table $table
	 */
	$table = $MySQL->getTable('customer');
	
	print_r($table);

When running the script the output will be:

	SmartPDO\MySQL\Table Object
	(
		[mysql:SmartPDO\MySQL\Table:private] => SmartPDO\MySQL Object
			(
				[pdo] => PDO Object
					(
					)

				[prefix:SmartPDO\MySQL:private] => spdo_
				[tables:SmartPDO\MySQL:private] => Array
					(
						[spdo_customer] => ID,name
						[spdo_licences] => ID,customerId,licenseId,expires
					)

			)

		[parameters:SmartPDO\MySQL\Table:private] => SmartPDO\Parameters Object
			(
				[columns:SmartPDO\Parameters:private] => Array
					(
						[0] => *
					)

				[command:SmartPDO\Parameters:private] => SELECT
				[mysqlTables:SmartPDO\Parameters:private] => Array
					(
						[spdo_customer] => ID,name
						[spdo_licences] => ID,customerId,licenseId,expires
					)

				[limit:SmartPDO\Parameters:private] => 
				[order:SmartPDO\Parameters:private] => 
				[prefix:SmartPDO\Parameters:private] => spdo_
				[joins:SmartPDO\Parameters:private] => 
				[table:SmartPDO\Parameters:private] => spdo_customer
				[tables:SmartPDO\Parameters:private] => Array
					(
						[0] => spdo_customer
					)

				[where:SmartPDO\Parameters:private] => 
			)

		[tableName:SmartPDO\MySQL\Table:private] => customer
	)


* mysql: SmartPDO MySQL object
* parameters: Object where all action can be add like WHERE, ORDER etc
* tableName: This is the 'master' table and will be used when no table is selected within the Table methods

# Loading all records

By default the SmartPDO does not have a limit within fetching rows.
	/**
	 * Get a table from the database
	 *
	 * @var \SmartPDO\MySQL\Table $table
	 */
	$table = $MySQL->getTable('customer')->addWhere('ID', 1);

	/** 
	 * @var \SmartPDO\MySQL\Table\Rows $rows
	 */
	$rows = $table->execute();

	print_r($rows->rowCount());
	echo PHP_EOL;
	print_r($rows->getRows());

When running the script the output will be:

	3
	Array
	(
		[0] => Array
			(
				[ID] => 1
				[name] => Customer abc
			)
		[1] => Array
			(
				[ID] => 2
				[name] => Customer def
			)
		[2] => Array
			(
				[ID] => 3
				[name] => Customer ghi
			)
	)
	SELECT *
		FROM `spdo_customer`
	WHERE 1

* First line states the count of all available rows
* Array is the result object as stated
* The used QueryString

# Loading records with WHERE

Like the previous example, but now with a adWhere added

	/**
	 * Get a table from the database
	 *
	 * @var \SmartPDO\MySQL\Table $table
	 */
	$table = $MySQL->getTable('customer')->addWhere('ID', 1);

	/** 
	 * @var \SmartPDO\MySQL\Table\Rows $rows
	 */
	$rows = $table->execute();

	print_r($rows->rowCount());
	echo PHP_EOL;
	print_r($rows->getRows());
	print_r($rows->getQuery());

	
When running the script the output will be:

	1
	Array
	(
		[0] => Array
			(
				[ID] => 1
				[name] => Customer abc
			)

	)
	SELECT *
		FROM `spdo_customer`
	WHERE 
		( `ID` = ? )
* First line states the count of all available rows
* Array is the result object as stated
* The used QueryString

# Loading records with an OR

You can add an OR at any point on the line.
the boolean in 'addOr' 
* True = Adding an OR group ( Default )
* False = adding an left-handed OR statement

Code ( True ):

	/**
	 * Get a table from the database
	 *
	 * @var \SmartPDO\MySQL\Table $table
	 */
	$table = $MySQL->getTable('customer')->addWhere('ID', 1)->addWhere('ID', 1)->addOr()->addWhere('ID', 1);

	/** 
	 * @var \SmartPDO\MySQL\Table\Rows $rows
	 */
	$rows = $table->execute();

	print_r($rows->getQuery());
	
When running the script the output will be:

	SELECT *
		FROM `spdo_customer`
	WHERE 
		( `ID` = ? AND `ID` = ? ) OR
		( `ID` = ? )

Code ( False ):

	/**
	 * Get a table from the database
	 *
	 * @var \SmartPDO\MySQL\Table $table
	 */
	$table = $MySQL->getTable('customer')->addWhere('ID', 1)->addWhere('ID', 1)->addOr(false)->addWhere('ID', 1);

	/** 
	 * @var \SmartPDO\MySQL\Table\Rows $rows
	 */
	$rows = $table->execute();

	print_r($rows->getQuery());
	
When running the script the output will be:

	SELECT *
		FROM `spdo_customer`
	WHERE 
		( `ID` = ? AND `ID` = ? OR `ID` = ? )

# Note

Since all example only used 1 table (No JOINS where used), the table prefix on columns is not used.

For the next few examples, JOINS, this will change!

# INNER JOIN

	/**
	 * Get a table from the database
	 *
	 * @var \SmartPDO\MySQL\Table $table
	 */
	$table = $MySQL->getTable('customer')->addWhere('ID', 1)->addInnerJoin('licences', 'customerId');


	/** 
	 * @var \SmartPDO\MySQL\Table\Rows $rows
	 */
	$rows = $table->execute();

	print_r($rows->getRows());
	print_r($rows->getQuery());
	
When running the script the output will be:

	Array
	(
		[0] => Array
			(
				[customer] => Array
					(
						[ID] => 1
						[Name] => Customer abc
					)
				[licences] => Array
					(
						[ID] => 1
						[CustomerId] => 1
						[LicenseId] => 1
						[Expires] => 
					)
			)
	)
	SELECT
		`spdo_customer`.`ID` as `customer.ID`, 
		`spdo_customer`.`name` as `customer.Name`, 
		`spdo_licences`.`ID` as `licences.ID`, 
		`spdo_licences`.`customerId` as `licences.CustomerId`, 
		`spdo_licences`.`licenseId` as `licences.LicenseId`, 
		`spdo_licences`.`expires` as `licences.Expires`
	FROM `spdo_customer`
	INNER JOIN `spdo_licences`
		ON `spdo_licences`.`customerId` = `spdo_customer`.`ID`WHERE 
		( `spdo_customer`.`ID` = ? )

Since we added a INNER JOIN:
* Multiple tables are used, causing all columns to get a ALIAS
* Due to the ALIAS there can no longer be a duplicate columns
* All Rows are now split in [TABLE][COLUMNS] instead of [COLUMNS]