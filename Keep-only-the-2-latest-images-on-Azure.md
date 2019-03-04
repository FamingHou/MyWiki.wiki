        #!/bin/bash -xe

        echo "Deleting images..."

        az acr repository list -n microshop | awk -F '["]' '{ print $2 }' | while read x; do
            if [[ $x == *service ]]; then
                i=0
                echo "Processing $x"
                az acr repository show-tags -n microshop --repository $x --orderby time_desc --detail | awk '/v[0-9]+\.[0-9]+\.*/' | awk -F '["]' '{ print $4 }' | while read y; do
                    if [[ $y == v* ]]; then
                        i=$(( $i + 1))
                        echo "index $i"
                        if [[ $i -ge 3 ]]; then
                            echo "Deleting $x:$y"
                            az acr repository delete -n microshop --image $x:$y --yes
                        fi
                    fi
                done
            fi
        done

        echo "Done. There should be no more than 2 latest images of each service."