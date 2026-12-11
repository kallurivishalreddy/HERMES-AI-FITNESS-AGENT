# FitForge - Hermes AI Fitness Agent

An intelligent, personalized, adaptive and evidence-based AI fitness and nutrition coach powered by Hermes Agent.

## Features

- Deep conversational personalization
- Personalized workout and nutrition programmes
- Progressive training and recovery management
- Evidence-based scientific knowledge
- Exercise database with 880 exercises
- Deterministic nutrition calculators
- Persistent personal memory
- Adaptive coaching and longitudinal check-ins
- Native Hermes learning capabilities

## Requirements

- Hermes Agent or Hermes Desktop
- A supported AI model and provider

## Installation - Recommended CLI Method

1. Download FitForge-v1.0.0.tar.gz from this repository.
2. Open PowerShell.
3. Run the following command:

    hermes profile import "$HOME\Downloads\FitForge-v1.0.0.tar.gz" --name fitforge

4. Verify the installation:

    hermes profile list

5. Open Hermes Desktop and select FitForge.
6. Configure your preferred AI model and start chatting.

Alternatively, launch FitForge directly:

    hermes -p fitforge chat

## Known Desktop Import Issue

Direct import through Hermes Desktop may fail with the error:

    profile_scope_mismatch

This issue was observed during Windows testing.
The native CLI import successfully created the FitForge profile.
Use the recommended CLI installation method as a workaround.

## Architecture

- Shared Hermes runtime
- Independent FitForge profile
- Customized SOUL.md
- Adaptive Fitness skill
- Fitness Nutrition skill
- Scientific knowledge resources
- Python calculators
- Native persistent memory

No additional agent framework or separate Hermes installation is required.

## Privacy

No personal fitness records, conversation history or personal credentials are included.

## Validation Status

- Python syntax validation: Passed
- Native CLI profile import: Passed
- Custom coaching components: Verified present
- Desktop direct import: Known issue
- Fresh-user coaching validation: Pending

## Disclaimer

For adult general fitness and wellness guidance.
Not a substitute for professional medical advice.

## Author

Kalluri Vishal Reddy
