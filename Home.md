# Simple Gameplay Experience

The Simple Gameplay Experience plugin is a data-oriented approach to setting up
your game. This documentation is in its early stages, and I plan to add
subpages that go into more depth on how to customize each of the extension
points of the plugin.

## Basic Data Types

### Pawn Data

The `USimplePawnDataBase` is the most basic building block of the gameplay
experience. It's how the gameplay experience knows which class to spawn, so any
custom Pawn Data types must derive from it.

### Gameplay Experience

The `USimpleGameplayExperienceBase` is the used at core of the gameplay
experience system. It sets up the most basic necessities for the plugin's main
function. As of right now that only consists of choosing the pawn. But in the
future I plan to support setting up UI and potentially enabling GameFeatures.

I'm not entirely sure I'll model the Simple Gameplay Experience _exactly_ after
Lyra's version. After researching some of the intricacies of Lyra's system, as
well as the taking a look at some of the more complex Gameplay Experience
examples, it seems like the gameplay experience was used to set up systems with
complex dependencies that were managed in a less-than-ideal fashion. I want to
avoid this and I'm still planning out the design.

## Extending the plugin

The Simple Gameplay Experience plugin comes with everything already set up to
make things easy to use. However, this is at the expense of over-generalizing
and over-simplifying. If your project is non-trivial, it's possible, even likely
that you have need of your own custom game state, player state, or game mode
class.  The Simple Gameplay Expeirience offers a couple ways to acheive this.
You could directly inherit from the classes the plugin provides. Or if you
prefer a more composition-oriented approach, you can add the relevant components
to the relevant classes.

### Game State
The game state should be responsible for caching the Experience Data that's
used to set up the game. The `USimpleExperienceGameStateComponent` is a fairly
trivial class that just holds caches the experience data.

### Player State
The player state should be responsible for caching the Pawn Data that's used
to set up the player pawn. The `USimpleExperiencePlayerStateComponent` manages
this logic entirely by using `InitializeComponent` to query the game state for
the cached current Experience.

### Game Mode

Most of the logic for how the Gameplay Experience works is set up with a custom
game mode. In particular it uses an actor component called
`SimpleExperienceGameplayModeComponent` to make some critical decisions.

#### Choose Experience
`ChooseExperience` is an extendable method that determines the experience to
load using a partially-ordering of potential sources. Override this function
to add additional sources to find the experience, or to change the ordering.

It's meant to be used in the GameMode's InitGameState function to cache the
experience in the game state.

#### GetPawnClassForController
`GetPawnClassForController` works exactly as
`UGameModeBase::GetDefaultPawnClass_ForController` and it's meant to be
directly called in that method. That is, it should determine which pawn class
to spawn in.

For the gameplay experience plugin in particular, it should query the player
state on the controller to find the pawn data that was cached when the
Simple Experience player state component was initialized.
