`class BusinessUnitOpened
{
	private $id, $name, $logo, $colors, $presidentId, $isOperational;
}

class BusinessUnitClosed
{
	private $id;
}

class BusinessUnitsPresidentReplaced
{
	private $exPresidentId, $newPresidentId, $newPresidentName;
}

class BusinessUnitRegisteredNewBudgetKey
{
	private $budgetKeyCode, $budgetKeyLabel;
}
	
class BusinessUnitRedefinedBudgetKey{}
	
class BusinessUnitUnregisteredBudgetKey{}

class BusinessUnitRegisteredNewBudgetCode{}

class BusinessUnitReplacedBudgetCode{}
	
class BusinessUnitUnregisteredBudgetCode{}
	
class BusinessUnitMadeOperational{}
	
class BusinessUnitMadeOrganizational{}

class BusinessUnitIncreasedSalesObjective
{
	private $month, $oldObjective, $newObjective, $delta;
}

class BusinessUnitDecreasedSalesObjective
{
	private $month, $oldObjective, $newObjective, $delta;
}
`