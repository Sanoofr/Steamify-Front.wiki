# Liste des contacts

Format JSON attendu : 
```
{"friendslist":
  [
    {
      "steamid": "IDSTEAM",
      "friend_since": TIMESTAMP,
      "communityvisibilitystate": ID_COMMUNITYVISIBILITY,
      "profilestate": ID_PROFILSTATE,
      "personaname": "NAME",
      "lastlogoff": TIMESTAMP,
      "profileurl": "URL_PROFIL",
      "avatar": "URL_AVATAR",
      "avatarmedium": "URL_AVATAR_MEDIUM",
      "avatarfull": "URL_AVATAR_FULL",
      "personastate": ID_PERSONASTATE
    },
    {...},
    {...},
    {...}
  ]
}
```