There are several validators provided with this package

## EntryRequired
	<Entry Text="{Binding Name}" HorizontalOptions="FillAndExpand" 
		v:Validation.Validator="{v:EntryRequired IsValid={Binding IsNameValid}, ErrorLabel={Reference NameInvalid} }" />

The fields for the `EntryRequired` are:-

_Optional_ `IsValid` is bound to a boolean variable that is set if this entry is valid.

_Optional_ `ErrorLabel` references a Label that is made invisible is this entry is invalid.

_Optional_ `ErrorStyle` references a Style that is applied to the Entry if the value is invalid.

_Optional_ `ErrorColor` references a Color that is applied to the Entry text if the value is invalid. **Note**, if both `ErrorStyle` is specified, then `ErrorColor` is ignored.


## NumericRequired
	<Entry Text="{Binding Age}" HorizontalOptions="FillAndExpand" 
		v:Validation.Validator="{v:NumericRequired IsValid={Binding IsAgeValid}, ErrorLabel={Reference AgeInvalid} }" />

The fields for the `NumericRequired` are:-

_Optional_ `IsValid` is bound to a boolean variable that is set if this entry is valid.

_Optional_ `ErrorLabel` references a Label that is made invisible is this entry is invalid.

_Optional_ `ErrorStyle` references a Style that is applied to the Entry if the value is invalid.

_Optional_ `ErrorColor` references a Color that is applied to the Entry text if the value is invalid. **Note**, if both `ErrorStyle` is specified, then `ErrorColor` is ignored.

## RegexValidator
	<Entry Text="{Binding Email}" HorizontalOptions="FillAndExpand" Placeholder="Email" 
		v:Validation.Validator="{v:RegexValidator Regex={Binding EmailRegex}, IsValid={Binding IsEmailValid}, ErrorLabel={Reference InvalidEmail} }" />

The fields for the `RegexValidator` are:-

_Optional_ `IsValid` is bound to a boolean variable that is set if this entry is valid.

_Optional_ `ErrorLabel` references a Label that is made invisible is this entry is invalid.

_Optional_ `ErrorStyle` references a Style that is applied to the Entry if the value is invalid.

_Optional_ `ErrorColor` references a Color that is applied to the Entry text if the value is invalid. **Note**, if both `ErrorStyle` is specified, then `ErrorColor` is ignored.

`Regex` is the regular expression that is used to check this field.

## CompareEntryValidator
	<Entry HorizontalOptions="FillAndExpand" IsPassword="True" Placeholder="Confirm Password" 
		v:Validation.Validator="{v:CompareEntryValidator CompareValue={Binding Source={x:Reference Password}, Path=Text}, ErrorLabel={Reference PasswordsDontMatch} }" />

The fields for the `CompareEntryValidator` are:-

_Optional_ `IsValid` is bound to a boolean variable that is set if this entry is valid.

_Optional_ `ErrorLabel` references a Label that is made invisible is this entry is invalid.

_Optional_ `ErrorStyle` references a Style that is applied to the Entry if the value is invalid.

_Optional_ `ErrorColor` references a Color that is applied to the Entry text if the value is invalid. **Note**, if both `ErrorStyle` is specified, then `ErrorColor` is ignored.

`CompareValue` is the value that is used to check this field against.

## CustomValidator
	<Entry HorizontalOptions="FillAndExpand" IsPassword="True" Placeholder="Type Hello" 
		v:Validation.Validator="{v:CustomValidator ValidationFunction={Binding CustomValidate}, ErrorLabel={Reference HelloNotEntered} }" />

The fields for the `CustomValidator` are:-

_Optional_ `IsValid` is bound to a boolean variable that is set if this entry is valid.

_Optional_ `ErrorLabel` references a Label that is made invisible is this entry is invalid.

_Optional_ `ErrorStyle` references a Style that is applied to the Entry if the value is invalid.

_Optional_ `ErrorColor` references a Color that is applied to the Entry text if the value is invalid. **Note**, if both `ErrorStyle` is specified, then `ErrorColor` is ignored.

`ValidationFunction` is the `Func<string, bool>` function that is used to validate the value.
