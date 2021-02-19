### This short guide will navigate you through the steps required in order to make a provider for monkey-dl
Notes:
* I have cloned the repo into a folder named monkey_dl, and modified the imports to use that.
* This guide will only cover websites that don't use the cloudflare antibot page.
* If you want to learn how to scrape websites this is not the place you are looking for, go [here](https://www.scrapingbee.com/blog/web-scraping-101-with-python/#3-requests--beautifulsoup) instead
* If you want to test your code (smth you should want to do) then copy paste the monkey_dl folder to the site-packages folder. [here](https://www.kite.com/python/answers/how-to-find-site-packages-in-python#:~:text=Use%20site.,-getusersitepackages()%20to&text=USER_SITE%20to%20specify%20the%20package,user%2Dspecific%20site%2Dpackages.) is how to find that folder.

#### Step 1
Of course you need a website you want to add support for.

So once you have found your desired website, you can move on to [step two](#step-2)

#### Step 2
Oh, you made it here? Nice!
Now then, first of all, take your time and focus on the sample code below

```python
import re
from util.Episode import Episode
from scrapers.base_scraper import BaseScraper
from util.Color import printer
import requests


def get_token():
    """
        This function here is a function unique to this provider.
        You can safely ignore this.
    """
    r = requests.get('https://shiro.is').text
    script = 'https://shiro.is' + re.search(r'src\=\"(\/static\/js\/main\..*?)\"', r)[1]  # noqa
    script = requests.get(script).text
    token = re.search(r'token\:\"(.*?)\"', script)[1]
    return token


class ShiroScraper(BaseScraper):
    """
        All of the magic takes place inside this class.
        There are three main things you need to pay mind to.
        I will leave a docstring to each one of them.
    """
    def __init__(self, url, start_episode, end_episode, session, gui=None, is_dub=False):  # noqa
        super().__init__(url, start_episode, end_episode, session, gui)
        self.token = get_token()

    def __set_download_link(self, episode: Episode):
        """
            This function will take in as input an episode link.
            And it will set the download link for that episode.
        """
        download_link = re.search(r'\"file\"\:\"(.*?)\"', requests.get(episode.href).text)[1]  # noqa
        episode.download_url = download_link

    def __collect_episodes(self):
        """
            a) A function that returns a list of episodes.
               In this function you will have to do most of the scraping.

            b) Add logic to the function that skips episodes not in the episode range the user specified.
               To do that you have self.start_episode and self.end_episode (both are integers).
               Make sure that the episodes returned in the list are only the episodes in between those two numbers.
        """  # noqa
        printer("INFO", "Extracting page URLs...", self.gui)

        #####################################################################
        """
            You can ignore this part,
            it simply makes a list of links
            that the for loop below can use.
        """
        slug = self.url.split('/')[-1]
        if slug == '':
            slug = self.url[:-1].split('/')[-1]
        if 'episode' in slug:
            api_link = 'https://ani.api-web.site/anime-episode/slug/' + slug
            r = requests.get(api_link, params={'token': self.token}).json()
            slug = r['data']['anime_slug']
        api_link = 'https://ani.api-web.site/anime/slug/' + slug
        r = requests.get(api_link, params={'token': self.token}).json()
        if r['status'] == 'Found':
            episodes = [
                [x['name'], 'https://ani.googledrive.stream/vidstreaming/vid-ad/' + x['videos'][0]['video_id'], x['episode_number']]  # noqa
                for x in r['data']['episodes']
            ]
        else:
            episodes = []
        ######################################################################

        super_eps = []
        for episode in episodes:
            if episode[2] < self.start_episode or episode[2] > self.end_episode:  # noqa
                """
                    This is my implementation of part (b).
                """  # noqa
                continue

            ep = Episode(episode[0], f'Episode - {episode[2]}')
            """
                The Episode class takes two parameters:
                    1) title
                    2) episode
                Both are strings by the way.
                I really don't know how the title is used,
                you can simply use the same value for both parameters.
                example: Episode('Episode - 1', 'Episode - 1')
            """
            try:
                self.__set_download_link(ep)
            except Exception:
                printer("ERROR", "Couldn't get a download link for episode: {}".format(ep.episode), self.gui)  # noqa
                continue
            super_eps.append(ep)
            # Appends an item of the class Episode to a list of episodes.
        return super_eps  # returns said list of episodes.

    def get_direct_links(self):
        """
            This function will be called by monkey_dl.
            So you can call this the heart of the provider.
            It is responsible for returning the episodes to monkey_dl.
            Generally you should copy paste it as is.
        """
        try:
            episodes = self.__collect_episodes()
            if len(episodes) > 0:
                return episodes
            else:
                return None

        except Exception as ex:
            printer("ERROR", str(ex), self.gui)
            return None

```
This is saved in ``monkey_dl/scrapers/shiro/shiro.py``

A provider/scraper should be saved in its own folder.

So make a folder for ur provider and also make an empty ``__init__.py`` file in that folder.

After that make a provider based on the sample code above.


#### Step 3
Now then, after you finished [step two](#step-2), you have to import it in monkey_dl.

To do that, go to ``monkey_dl/gui/GUI.py`` and you will see this on top:
```python
# ... more imports are here but i hid 'em
from monkey_dl.scrapers.nineanime.nineanime_scraper import NineAnimeScraper
from monkey_dl.scrapers.shiro.shiro import ShiroScraper
```
Just like that, you have to import the class of the scraper from its file.

after that you will find this if you scroll down
```python
    try:
        if "9anime" in anime_url:
            printer("INFO", "9Anime URL detected...", gui)
            scraper = NineAnimeScraper(
                anime_url, start_epi, end_epi, session, gui, token)
        elif "shiro" in anime_url:
            printer("INFO", "Shiro.is URL detected...", gui)
            scraper = ShiroScraper(anime_url, start_epi, end_epi, session, gui)
    except:
        # some code you dont really care about
```
Just like the ``elif`` for ``shiro`` you must make ur own ``elif`` and add it below all the other ``elifs`` (but not after the ``else``).


#### Finally
Simply make a PR and someone will check it to see if its ok for merge.

If its not ok to be merged then that someone will either close the PR or make any necessary changes to fix it.

### Disclaimer:
This guide is only for those that already know how to scrape websites using python.