const result = await createArtifact({
    artifactType: "expo",
    slug: "mobile",
    previewPath: "/",
    title: "AeroSync"
});
console.log(JSON.stringify(result));
{"success":true,"artifactId":"artifac ts/mobile","ports":{"expo":18115}}
const result = await generateImageAsync({
    images: [
        {
            prompt: "AeroSync app icon — sleek aviation/aerospace themed logo. A stylized aircraft silhouette integrated with a modern circular sync/orbit ring, deep blue gradient (#1565C0 to #0D47A1), white aircraft, clean minimal vector design, premium dark blue background, professional productivity app icon, no text, sharp edges, glassmorphism sheen",
            outputPath: "artifacts/mobile/assets/images/icon.png",
            aspectRatio: "1:1",
            negativePrompt: "text, letters, words, blurry, low quality, photorealistic"
        }
    ]
});
console.log(JSON.stringify(result));
{"workflowId":"ImageGenerationWorkflo w-b5839cb2-1b38-4653-96ab-62b0110d131 e","workflowAlias":"imagegen-vacant-s ongbird","status":"started","imagePat hs":["artifacts/mobile/assets/images/ icon.png"]}
{
  "name": "@workspace/mobile",
  "version": "0.0.0",
  "private": true,
  "main": "expo-router/entry",
  "scripts": {
    "dev": "EXPO_PACKAGER_PROXY_URL=https://$REPLIT_EXPO_DEV_DOMAIN EXPO_PUBLIC_DOMAIN=$REPLIT_DEV_DOMAIN EXPO_PUBLIC_REPL_ID=$REPL_ID REACT_NATIVE_PACKAGER_HOSTNAME=$REPLIT_DEV_DOMAIN pnpm exec expo start --localhost --port $PORT",
    "build": "node scripts/build.js",
    "serve": "node server/serve.js",
    "typecheck": "tsc -p tsconfig.json --noEmit"
  },
  "devDependencies": {
    "@babel/core": "^7.25.2",
    "@expo-google-fonts/inter": "^0.4.0",
    "@expo/cli": "54.0.23",
    "@expo/ngrok": "^4.1.0",
    "@expo/vector-icons": "^15.0.3",
    "@react-native-async-storage/async-storage": "2.2.0",
    "@stardazed/streams-text-encoding": "^1.0.2",
    "@tanstack/react-query": "catalog:",
    "@types/react": "~19.1.10",
    "@types/react-dom": "~19.1.7",
    "@ungap/structured-clone": "^1.3.0",
    "@workspace/api-client-react": "workspace:*",
    "babel-plugin-react-compiler": "^19.0.0-beta-e993439-20250117",
    "expo": "~54.0.27",
    "expo-blur": "~15.0.8",
    "expo-constants": "~18.0.11",
    "expo-font": "~14.0.10",
    "expo-glass-effect": "~0.1.4",
    "expo-haptics": "~15.0.8",
    "expo-image": "~3.0.11",
    "expo-image-picker": "~17.0.9",
    "expo-linear-gradient": "~15.0.8",
    "expo-linking": "~8.0.10",
    "expo-location": "~19.0.8",
    "expo-router": "~6.0.17",
    "expo-splash-screen": "~31.0.12",
    "expo-status-bar": "~3.0.9",
    "expo-symbols": "~1.0.8",
    "expo-system-ui": "~6.0.9",
    "expo-web-browser": "~15.0.10",
    "react": "catalog:",
    "react-dom": "catalog:",
    "react-native": "0.81.5",
    "react-native-gesture-handler": "~2.28.0",
    "react-native-keyboard-controller": "1.18.5",
    "react-native-reanimated": "~4.1.1",
    "react-native-safe-area-context": "~5.6.0",
    "react-native-screens": "~4.16.0",
    "react-native-svg": "15.12.1",
    "react-native-web": "^0.21.0",
    "react-native-worklets": "0.5.1",
    "typescript": "~5.9.2",
    "zod": "catalog:",
    "zod-validation-error": "^3.4.0"
  }
}
const colors = {
  light: {
    background: "#F0F4FF",
    foreground: "#0A0F2E",
    card: "#FFFFFF",
    cardForeground: "#0A0F2E",
    primary: "#1565C0",
artifacts/mobile/hooks/useColors.ts
artifacts/mobile/constants/seedData.ts
artifacts/mobile/context/AppContext.tsx
artifacts/mobile/components/ProgressRing.tsx
artifacts/mobile/components/AssignmentCard.tsx
artifacts/mobile/components/TimetableSlot.tsx
artifacts/mobile/components/ExamCard.tsx
artifacts/mobile/components/SubjectCard.tsx
artifacts/mobile/components/FAB.tsx
artifacts/mobile/app/(tabs)/timetable.tsx
artifacts/mobile/app/(tabs)/assignments.tsx

artifacts/mobile/app/(tabs)/subjects.ts