Remote node authentication is global between nodes. It requires an admin to allow node to node access.

Remote node authentication is done solely with HTTP basic auth.

Local auth uses your frameworks local auth mechanisms (cookies, tokens, basic auth). - Local refers to local access to the restful API. This is useful for frameworks like react, vue, or angular to get access to data, and enable a more client heavy UI.