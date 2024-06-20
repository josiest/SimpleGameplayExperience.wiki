# Simple Gameplay Experience

The Simple Gameplay Experience plugin is a data-oriented approach to setting up
your game. This documentation is in its early stages, and I plan to add
subpages that go into more depth on how to customize each of the extension
points of the plugin.

## Basic Data Types and Extension Points

### Pawn Data

The `USimplePawnDataBase` is the most basic building block of the gameplay
experience. It's how the gameplay experience knows which class to spawn, so any
custom Pawn Data types must derive from it.

In particular, make sure you override the `GetPawnClass` method which is hwo the
Gameplay Experience System assigns the pawn class in the game mode. This is set
up as a virtual method so that you can set up specific pawn classes in your
custom data assets.

### Gameplay Experience

The `USimpleGameplayExperienceBase` is the used at core of the gameplay experience
system. It sets up the most basic necessities for the plugin's main function.
As of right now that only consists of choosing the pawn. But in the future I
plan to support setting up UI and potentially enabling GameFeatures.

I'm not entirely sure I'll model the Simple Gameplay Experience _exactly_ after
Lyra's version. After researching some of the intricacies of Lyra's system, as
well as the taking a look at some of the more complex Gameplay Experience examples,
it seems like the gameplay experience was used to set up systems with complex
dependencies that were managed in a less-than-ideal fashion. I want to avoid
this and I'm still planning out the design.

## Extending the Gameplay Experience plugin

The Simple Gameplay Experience plugin comes with everything already set up to
make things easy to use. However, this is at the expense of over-generalizing
and over-simplifying. If your project is non-trivial, its possible, even likely
that have need of your own custom game state, player state, or game mode class.
The Simple Gameplay Expeirience offers a couple ways to acheive this. You could
directly inherit from the classes the plugin provides. Or if you prefer a more
composition-oriented approach, you can add the relevant components to the
relevant classes.

### Player State

### Game State

### Game Mode
