# addInnerJoin - 1

Code: 

	<?php
	
	/**
	 * addInnerJoin - Example #1
	 *
	 * Since addInnerJoin only holds 1 paramter:
	 * - @param $targetColumn  = customerID ( %masterTable%ID )
	 * - @param $sourceTable   = customer	( %masterTable )
	 * - @param $sourceColumn  = ID
	 *
	 * @var \SmartPDO\MySQL\Table\Rows $rows
	 */
	$rows = $MySQL->getTable ( 'customer' )->addInnerJoin ( 'licences' )->execute ();
	
	echo $rows->rowCount () . " - ";
	print_r ( $rows->getRows () );
	print_r ( $rows->getQuery () );
	

Result: 

	2 - Array
	(
	    [0] => Array
	        (
	            [customer] => Array
	                (
	                    [ID] => 1
	                    [Name] => Customer abc
	                    [Info] => 
	                )
	
	            [licences] => Array
	                (
	                    [ID] => 1
	                    [CustomerId] => 1
	                    [LicenseId] => 1
	                    [Expires] => 
	                )
	
	        )
	
	    [1] => Array
	        (
	            [customer] => Array
	                (
	                    [ID] => 2
	                    [Name] => Customer def
	                    [Info] => 
	                )
	
	            [licences] => Array
	                (
	                    [ID] => 2
	                    [CustomerId] => 2
	                    [LicenseId] => 1000
	                    [Expires] => 
	                )
	
	        )
	
	)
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

# addInnerJoin - 2

Code: 

	<?php
	
	/**
	 * addInnerJoin - Example #2
	 *
	 * Since addInnerJoin only holds 2 paramter:
	 * - @param $sourceTable   = customer	( %masterTable )
	 * - @param $sourceColumn  = ID
	 *
	 * @var \SmartPDO\MySQL\Table\Rows $rows
	 */
	$rows = $MySQL->getTable ( 'customer' )->addInnerJoin ( 'licences', 'customerID' )->execute ();
	
	echo $rows->rowCount () . " - ";
	print_r ( $rows->getRows () );
	print_r ( $rows->getQuery () );

Result: 

	2 - Array
	(
	    [0] => Array
	        (
	            [customer] => Array
	                (
	                    [ID] => 1
	                    [Name] => Customer abc
	                    [Info] => 
	                )
	
	            [licences] => Array
	                (
	                    [ID] => 1
	                    [CustomerId] => 1
	                    [LicenseId] => 1
	                    [Expires] => 
	                )
	
	        )
	
	    [1] => Array
	        (
	            [customer] => Array
	                (
	                    [ID] => 2
	                    [Name] => Customer def
	                    [Info] => 
	                )
	
	            [licences] => Array
	                (
	                    [ID] => 2
	                    [CustomerId] => 2
	                    [LicenseId] => 1000
	                    [Expires] => 
	                )
	
	        )
	
	)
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

# addInnerJoin - 3

Code: 

	<?php
	
	/**
	 * addInnerJoin - Example #3
	 *
	 * addInnerJoin parameters are all defined
	 *
	 * @var \SmartPDO\MySQL\Table\Rows $rows
	 */
	$rows = $MySQL->getTable ( 'customer' )->addInnerJoin ( 'licences', 'customerID', 'customer', 'ID' )->execute ();
	
	echo $rows->rowCount () . " - ";
	print_r ( $rows->getRows () );
	print_r ( $rows->getQuery () );

Result: 

	2 - Array
	(
	    [0] => Array
	        (
	            [customer] => Array
	                (
	                    [ID] => 1
	                    [Name] => Customer abc
	                    [Info] => 
	                )
	
	            [licences] => Array
	                (
	                    [ID] => 1
	                    [CustomerId] => 1
	                    [LicenseId] => 1
	                    [Expires] => 
	                )
	
	        )
	
	    [1] => Array
	        (
	            [customer] => Array
	                (
	                    [ID] => 2
	                    [Name] => Customer def
	                    [Info] => 
	                )
	
	            [licences] => Array
	                (
	                    [ID] => 2
	                    [CustomerId] => 2
	                    [LicenseId] => 1000
	                    [Expires] => 
	                )
	
	        )
	
	)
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
