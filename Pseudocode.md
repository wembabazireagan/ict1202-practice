# Pseudocode-water billing systems

```tex 
START
WATER BILLING SYSTEM
Group E-G12

INPUT waterUsed

IF waterUsed is not a whole number
    OUTPUT "Invalid water input!!"
    END
END IF

IF waterUsed < 0 OR waterUsed > 500
    OUTPUT "Water used must be 0 to 500"
    END
END IF

INPUT sewer

IF sewer is not a whole number
    OUTPUT "Invalid sewer input"
    END
END IF

IF sewer != 0 AND sewer != 1
    OUTPUT "Sewer answer must be 1 or 0"
    END
END IF

IF waterUsed <= 10
    rate = 2500
    band = 1

ELSE IF waterUsed <= 30
    rate = 3000
    band = 2

ELSE
    rate = 3500
    band = 3
END IF

waterCharge = waterUsed * rate

IF sewer = 1
    surcharge = waterCharge * 20 / 100
ELSE
    surcharge = 0
END IF

total = waterCharge + surcharge

OUTPUT waterUsed
OUTPUT rate
OUTPUT waterCharge
OUTPUT surcharge
OUTPUT total

IF waterUsed > 0
    OUTPUT total / waterUsed
ELSE
    OUTPUT "No water used"
END IF

IF band = 3
    OUTPUT "High water use!!"
END IF

END
