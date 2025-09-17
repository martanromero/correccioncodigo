import pandas as pd

df = pd.read_csv("games.csv")
season = df[df['SEASON'] == 2019].copy()
season['TOTAL_POINTS'] = season['HOME_PTS'] + season['AWAY_PTS']

sample = season[['GAME_DATE', 'HOME_TEAM', 'AWAY_TEAM', 'HOME_PTS', 'AWAY_PTS', 'TOTAL_POINTS']].head(500)
sample_records = sample.to_dict("records")

def bubble_sort(arr, key):
    n = len(arr)
    for i in range(n):
        for j in range(0, n - i - 1):
            if arr[j][key] < arr[j + 1][key]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
    return arr

sorted_games = bubble_sort(sample_records, "TOTAL_POINTS")

for g in sorted_games[:10]:
    print(f"{g['GAME_DATE']}: {g['HOME_TEAM']} {g['HOME_PTS']} "
          f"vs {g['AWAY_TEAM']} {g['AWAY_PTS']} "
          f"(Total: {g['TOTAL_POINTS']})")

sorted_df = pd.DataFrame(sorted_games)
print(sorted_df.head())
# correccioncodigo
