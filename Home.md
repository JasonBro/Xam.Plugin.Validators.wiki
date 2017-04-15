![Xam.Plugin.Validators](https://cloud.githubusercontent.com/assets/1178225/25010890/65238972-2063-11e7-83c9-0bc5bd96a15b.png)

# Getting Started

To use this package, declare the following in the following namespace in in your .xaml file:-

	xmlns:v="clr-namespace:Xam.Plugin.Validators;assembly=Xam.Plugin.Validators"

Then add the validators to your entries as attached properties (click [**here**](https://github.com/JasonBro/Xam.Plugin.Validators/wiki/Validators) for a list of validators):-

	<Entry Text="{Binding Name}" 
			v:Validation.Validator="{v:EntryRequired IsValid={Binding IsNameValid}, ErrorLabel={Reference NameInvalid} }"
			/>

and add an optional label to display the error message:-

	<Label x:Name="NameInvalid" Text="Please enter a name" TextColor="Red" HorizontalOptions="Center" />

Finally, the Xam.Plugin.Validators must be loaded at runtime. Either add the line

	[assembly: XamlCompilation(XamlCompilationOptions.Compile)]

to your AssemblyInfo.cs file to make Xamarin compile the xaml at build time (which in my opinion is by far the best approach),
or add:-

	Validation.Init();

to the constructor of the app. e.g.

	public partial class App : Application
	{
		public App()
		{
			InitializeComponent();

			Validation.Init();

			MainPage = new MainPage { BindingContext = new MainPageViewModel () };
		}

		...

