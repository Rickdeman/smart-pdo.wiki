# insert - 1

Code: 

	<?php
	
	/**
	 * addInsert - Example #2
	 *
	 * When INSERT in the database the 'insert ()' must be called first! due to checks
	 * For example: You cannot do an INSERT when you do an SELECT
	 *
	 * @var \SmartPDO\MySQL\Table $table
	 */
	$table = $MySQL->getTable ( 'customer' )->insert ();
	
	/**
	 *
	 * @var \SmartPDO\MySQL\Table\Rows $row
	 */
	$row = $table->addInsert ( 'name', 'Customer test' )->execute ();
	
	echo "ID : '" . $rows->getInsertedID () . "'" . PHP_EOL;
	print_r ( $rows->getQuery () );
	

Result: 

	ID : ''
	SELECT
		`spdo_customer`.`ID` as `customer.ID`, 
		`spdo_customer`.`name` as `customer.Name`, 
		`spdo_customer`.`info` as `customer.Info`, 
		`spdo_licences`.`ID` as `licences.ID`, 
		`spdo_licences`.`customerId` as `licences.CustomerId`, 
		`spdo_licences`.`licenseId` as `licences.LicenseId`, 
		`spdo_licences`.`expires` as `licences.Expires`
	FROM `spdo_customer`
	INNER JOIN `spdo_licences`
		ON `spdo_licences`.`customerID` = `spdo_customer`.`ID`
	WHERE 1

# insert - 2

Code: 

	<?php
	
	/**
	 * addInsert - Example #2
	 *
	 * When INSERT in the database the 'insert ()' must be called first! due to checks
	 * For example: You cannot do an INSERT when you do an SELECT
	 *
	 * @var \SmartPDO\MySQL\Table $table
	 */
	$table = $MySQL->getTable ( 'customer' )->insert ();
	
	/**
	 *
	 * @var \SmartPDO\MySQL\Table\Rows $rows
	 */
	$rows = $table->addInsert ( 'name', 'Customer test' )->addInsert ( 'info', 'HelloWorld' )->execute ();
	
	echo "ID : '" . $rows->getInsertedID () . "'" . PHP_EOL;
	print_r ( $rows->getQuery () );
	

Result: 

	ID : '5'
	INSERT INTO `spdo_customer` (`name`, `info`) VALUES (?, ?)