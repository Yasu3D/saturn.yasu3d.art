# Card Support
SATURN supports logging into profiles with an IC card, as long as you are using an external Input/Output solution that implements an IC card reader.

> [!IMPORTANT]
> A profile can only be associated with one IC card at a time.

## Login
Behaviour differs slightly, depending on if the `Public Profiles` option is turned ON or OFF:

### Public Profiles ON
- When logging in with a new IC card, you can choose between creating a new profile, or linking a profile with no associated IC card to the newly scanned IC card.
- When logging in with a known IC card, you will be logged into the profile associated with the IC card.

### Public Profiles OFF
- When logging in with a new IC card, you can only create a new profile.
- When logging in with a known IC card, you will be logged into the profile associated with the IC card.

## Managing Cards
The IC card associated with a profile can be removed in the Test Menu.
1. After startup finishes, press the TEST button to go to the Test Menu.
2. Select **MANAGE DATA**
3. Select **PROFILES**
4. Select the Profile you wish to remove the IC card from.
5. Select **UN-LINK CARD**.