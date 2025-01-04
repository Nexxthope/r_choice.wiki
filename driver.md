      choices = [1, 2]
            chosen_option = random.choice(choices)

            if chosen_option == 1:
                driver.get('bob 1')
                time.sleep(10)
                print(f'URL 1 open for profile {profile_id}')
                            
            else:
                driver.get('alice')
                time.sleep(10)
                print(f'URL 2 open for profile ля {profile_id}')