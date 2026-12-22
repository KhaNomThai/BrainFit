# BrainFit

BrainFit is a Thai-language mobile app with eight short games for practicing memory, attention and reasoning. Players can match words, identify sounds, solve arithmetic problems or recall details from a story.

## App preview

| Welcome and instructions | Game menu |
| :---: | :---: |
| <img src="docs/welcome.png" width="280" alt="BrainFit introduction and start button"> | <img src="docs/games.png" width="280" alt="Eight games grouped by registration, attention or calculation, and recall"> |

*These previews use the React Native screen components rendered locally with React Native Web. Native spacing may vary.*

## Explore the app

- [Game menu](screens/Menu/GameScreen.js) groups activities by the skill they exercise.
- [Mini-games](screens/Gamescreen) include picture search, word matching and timed arithmetic.
- [Cognitive questionnaire](screens/Menu/CognitiveTestScreen.js) provides a separate six-item activity.

## Development

The app uses JavaScript, React Native and Expo. A shared [API client](api.js) sends requests to a Google Sheets backend.

Install Node.js and npm, then run the following from the repository root with an Android development environment configured.

```sh
npm ci
npm run android
```

For subsequent sessions, use `npm start` to start Metro. To test account and score features, configure a development endpoint in `api.js` and use sample data.

## 📈 Future Enhancements
- Add Firebase for real-time data tracking  
- Include personalized training recommendations  
- Introduce leaderboard and progress analytics  

---
